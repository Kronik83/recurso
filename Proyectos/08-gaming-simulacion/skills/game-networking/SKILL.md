---
name: Game Networking
description: Arquitectura de red para juegos multijugador, predicción del cliente, reconciliación, lag compensation, rollback netcode, lobby, matchmaking y anti-cheat.
---

# Game Networking

## Descripción general

El networking en juegos es uno de los sistemas más desafiantes: requiere sincronizar estado en tiempo real entre múltiples clientes y un servidor, tolerar latencia variable y pérdida de paquetes, y prevenir trampas. Este skill cubre las técnicas estándar de la industria para networking de juegos.

## Modelos de autoridad

### Server Authority (Recomendado)

```
Servidor: Autoridad total sobre el estado del juego
  ├── Posiciones, físicas, colisiones
  ├── Puntuación, inventario, progresión
  ├── Spawn de objetos y NPCs
  └── Validación de inputs y acciones

Cliente: Envía inputs, recibe estado, predice localmente
  ├── Renderizado y audio
  ├── Animaciones (cosméticas)
  ├── UI y HUD
  └── Predicción de movimiento propio
```

### Authoritative vs. Non-Authoritative

| Aspecto | Server Authority | Peer-to-Peer | Client Authority |
|---------|-----------------|--------------|------------------|
| Anti-cheat | Fuerte | Débil | Débil |
| Latencia percibida | Mayor | Menor | Menor |
| Costo servidor | Alto | Bajo | Medio |
| Desconexión host | Recuperable | Fin partida | Fin partida |
| Determinismo | No necesario | Esencial | Parcial |

## Predicción del cliente y reconciliación

### Algoritmo

```
Frame N: Cliente envía input[N] al servidor
         Cliente aplica input[N] localmente (predicción)
         Cliente renderiza estado predicho inmediatamente

Frame N+1: Servidor recibe input[N]
           Servidor procesa input[N] → estado_server[N]
           Servidor envía snapshot[N] a todos los clientes

Frame N+2: Cliente recibe snapshot[N]
           Cliente compara estado_server[N] vs estado_predicho[N]
           Si difieren → reconciliación
           Cliente aplica inputs[N+1..N+K] sobre estado_server[N]
```

### Implementación

```cpp
struct ClientInput {
    uint32_t sequence;
    float forward, right;    // movimiento (-1 a 1)
    float pitch, yaw;        // rotación cámara
    bool jump, fire, reload;
    uint8_t checksum;        // anti-tamper
};

struct Snapshot {
    uint32_t sequence;
    uint32_t ack;            // último input procesado
    struct EntityState {
        uint16_t id;
        Vec3 position;
        Quat rotation;
        Vec3 velocity;
        float health;
    };
    std::vector<EntityState> entities;
    uint32_t crc32;
};

class ClientPrediction {
public:
    void applyInput(ClientInput input) {
        m_pendingInputs.push(input);
        // Predict local movement
        Vec3 acceleration = computeAcceleration(input);
        m_predictedState.velocity += acceleration * m_fixedDt;
        m_predictedState.position += m_predictedState.velocity * m_fixedDt;
    }

    void reconcile(const Snapshot& serverState) {
        // Find the last confirmed input
        while (!m_pendingInputs.empty() &&
               m_pendingInputs.front().sequence <= serverState.ack) {
            m_pendingInputs.pop();
        }

        // Reset to server state
        m_predictedState = serverState.entities[0]; // our player

        // Re-apply pending inputs
        auto tempQueue = m_pendingInputs;
        while (!tempQueue.empty()) {
            auto input = tempQueue.front(); tempQueue.pop();
            applyPrediction(input, m_predictedState);
        }
    }

private:
    std::queue<ClientInput> m_pendingInputs;
    EntityState m_predictedState;
};
```

## Lag Compensation

```cpp
class LagCompensation {
public:
    void recordPlayerState(Player& player, uint32_t frame, float time) {
        m_history[player.id].push_back({frame, time, player.position, player.rotation});
        // Keep last 1 second of history
        while (m_history[player.id].size() > 60)
            m_history[player.id].pop_front();
    }

    EntityState getStateAtTime(PlayerId id, float targetTime) {
        auto& history = m_history[id];
        if (history.empty()) return {};

        // Binary search for the state closest to targetTime
        auto it = std::lower_bound(history.begin(), history.end(), targetTime,
            [](const StateRecord& r, float t) { return r.time < t; });

        if (it == history.begin()) return it->state;
        if (it == history.end()) return history.back().state;

        // Interpolate between two closest states
        auto& prev = *(it - 1);
        auto& next = *it;
        float t = (targetTime - prev.time) / (next.time - prev.time);
        t = std::clamp(t, 0.0f, 1.0f);

        return interpolate(prev.state, next.state, t);
    }

    // Para hitscan: retroceder el tiempo del jugador objetivo
    bool hitscanCheck(Vec3 rayOrigin, Vec3 rayDir, PlayerId target, float fireTime) {
        auto targetState = getStateAtTime(target, fireTime);
        Ray ray(rayOrigin, rayDir);
        return ray.intersects(targetState.position, 0.5f); // 0.5m radius
    }

private:
    struct StateRecord {
        uint32_t frame;
        float time;
        EntityState state;
    };
    std::unordered_map<PlayerId, std::deque<StateRecord>> m_history; // 1 second
};
```

## Delta Compression

```cpp
class DeltaCompressor {
public:
    struct Delta {
        uint16_t changedFields; // bitmask
        // Solo los campos que cambiaron
        std::optional<Vec3> position;
        std::optional<Quat> rotation;
        std::optional<Vec3> velocity;
        std::optional<float> health;
    };

    Delta computeDelta(const EntityState& current, const EntityState& previous) {
        Delta d;
        if (current.position != previous.position)
            d.position = current.position, d.changedFields |= POSITION;
        if (current.rotation != previous.rotation)
            d.rotation = current.rotation, d.changedFields |= ROTATION;
        if (current.velocity != previous.velocity)
            d.velocity = current.velocity, d.changedFields |= VELOCITY;
        if (current.health != previous.health)
            d.health = current.health, d.changedFields |= HEALTH;
        return d;
    }

    std::vector<uint8_t> encode(const std::vector<Delta>& deltas) {
        std::vector<uint8_t> buffer;
        BitWriter writer(buffer);

        writer.write(static_cast<uint32_t>(deltas.size()), 16);

        for (auto& d : deltas) {
            writer.write(d.changedFields, 16);
            if (d.changedFields & POSITION)
                encodeVec3(writer, *d.position);
            if (d.changedFields & ROTATION)
                encodeQuat(writer, *d.rotation);
            if (d.changedFields & VELOCITY)
                encodeVec3(writer, *d.velocity);
            if (d.changedFields & HEALTH)
                writer.writeFloat(*d.health, 0, 100, 8);
        }

        return buffer;
    }

private:
    void encodeVec3(BitWriter& w, const Vec3& v) {
        // Quantize to 16 bits per component
        w.write(static_cast<int16_t>(v.x * 100.0f), 16);
        w.write(static_cast<int16_t>(v.y * 100.0f), 16);
        w.write(static_cast<int16_t>(v.z * 100.0f), 16);
    }

    void encodeQuat(BitWriter& w, const Quat& q) {
        // Smallest three representation
        float maxVal = std::max({std::abs(q.x), std::abs(q.y), std::abs(q.z), std::abs(q.w)});
        int maxIdx = (maxVal == std::abs(q.w)) ? 0 :
                     (maxVal == std::abs(q.x)) ? 1 :
                     (maxVal == std::abs(q.y)) ? 2 : 3;
        w.write(maxIdx, 2);
        float vals[3] = {q.x, q.y, q.z};
        if (maxIdx == 0) { vals[0] = q.y; vals[1] = q.z; }
        // Encode 3 components with 16 bits each
        for (int i = 0; i < 3; i++)
            w.write(static_cast<int16_t>(vals[i] * 32767.0f), 16);
    }
};
```

## Rollback Netcode (GGPO-style)

```cpp
class RollbackNetcode {
public:
    void saveState(uint32_t frame) {
        m_savedStates[frame] = serializeFullState();
        // Keep last 4 frames for rollback
        if (m_savedStates.size() > 4)
            m_savedStates.erase(m_savedStates.begin());
    }

    void receiveRemoteInput(uint32_t frame, const PlayerInput& input) {
        m_remoteInputs[input.playerId][frame] = input;

        // If we already predicted past this frame, rollback
        if (frame < m_currentFrame) {
            rollback(frame);
        }
    }

    void rollback(uint32_t targetFrame) {
        // Restore state at targetFrame
        deserializeFullState(m_savedStates[targetFrame]);

        // Re-simulate from targetFrame to currentFrame
        for (uint32_t f = targetFrame; f <= m_currentFrame; f++) {
            for (auto& [playerId, inputs] : m_remoteInputs) {
                if (inputs.count(f)) {
                    m_players[playerId].applyInput(inputs[f]);
                }
            }
            advanceSimulation();
        }
    }

    uint32_t predictAndSimulate(uint32_t frame, const PlayerInput& localInput) {
        saveState(frame);
        m_players[0].applyInput(localInput);
        // Predict missing remote inputs (use last known)
        for (size_t i = 1; i < m_players.size(); i++) {
            if (!m_remoteInputs[i].count(frame)) {
                m_players[i].applyInput(predictInput(i, frame));
            }
        }
        advanceSimulation();
        return ++m_currentFrame;
    }

private:
    std::map<uint32_t, std::vector<uint8_t>> m_savedStates; // frame → state
    std::unordered_map<int, std::map<uint32_t, PlayerInput>> m_remoteInputs;
    uint32_t m_currentFrame = 0;
    std::vector<Player> m_players;
};
```

## Matchmaking y Lobby

### Sistema de matchmaking básico

```cpp
struct PlayerProfile {
    uint64_t id;
    float skill;       // MMR / Elo
    float latency;     // average ping
    Region region;
    std::vector<GameMode> preferredModes;
    bool inParty;
};

class Matchmaker {
public:
    MatchResult findMatch(const std::vector<PlayerProfile>& queue, GameMode mode) {
        // Group by region first
        auto byRegion = groupByRegion(queue);

        for (auto& [region, players] : byRegion) {
            // Sort by skill
            std::sort(players.begin(), players.end(),
                [](auto& a, auto& b) { return a.skill < b.skill; });

            // Greedy: form groups of N with similar skill
            const int teamSize = getTeamSize(mode);
            for (size_t i = 0; i + teamSize * 2 <= players.size(); i += teamSize * 2) {
                float team1Skill = avgSkill(players, i, teamSize);
                float team2Skill = avgSkill(players, i + teamSize, teamSize);

                if (std::abs(team1Skill - team2Skill) < 100.0f) { // tolerance
                    return createMatch(players, i, teamSize, mode);
                }
            }
        }
        return {}; // No match found
    }

private:
    float avgSkill(const std::vector<PlayerProfile>& players, size_t start, size_t count) {
        float sum = 0;
        for (size_t i = start; i < start + count; i++)
            sum += players[i].skill;
        return sum / count;
    }
};
```

## Anti-cheat

### Técnicas del lado servidor

```cpp
class ServerAntiCheat {
public:
    bool validateInput(Player& player, const ClientInput& input) {
        // Speedhack detection
        float movementMagnitude = std::sqrt(input.forward * input.forward +
                                             input.right * input.right);
        if (movementMagnitude > 1.1f) { // multa de 1.0 + tolerancia
            reportSuspicious(player, "Speedhack: input magnitude > 1.0");
            return false;
        }

        // Rate limiting
        auto now = getCurrentTime();
        auto& lastInput = m_lastInputTime[player.id];
        if (now - lastInput < 5ms) {
            reportSuspicious(player, "Input rate too high");
            return false;
        }
        lastInput = now;

        // Position validation
        Vec3 predictedPos = predictPosition(player, input);
        float dist = distance(predictedPos, player.position);
        if (dist > m_maxMovementPerTick) {
            reportSuspicious(player, "Position mismatch");
            return false;
        }

        // Aim validation (aimbot detection)
        if (detectAimbot(player, input)) return false;

        return true;
    }

    bool detectAimbot(Player& player, const ClientInput& input) {
        // Check if crosshair snaps to targets too perfectly
        if (m_aimHistory[player.id].size() > 10) {
            auto& history = m_aimHistory[player.id];
            float avgDelta = 0;
            for (size_t i = 1; i < history.size(); i++) {
                avgDelta += angleBetween(history[i-1].yaw, history[i].yaw);
            }
            avgDelta /= history.size() - 1;

            // Aimbots often have zero delta (perfect tracking) or
            // instant snap with zero intermediate frames
            if (avgDelta < 0.001f) return true;
        }

        m_aimHistory[player.id].push_back({input.yaw, input.pitch});
        if (m_aimHistory[player.id].size() > 100)
            m_aimHistory[player.id].pop_front();

        return false;
    }

private:
    std::unordered_map<PlayerId, TimePoint> m_lastInputTime;
    std::unordered_map<PlayerId, std::deque<AimRecord>> m_aimHistory;
    float m_maxMovementPerTick = 5.0f; // unidades/frame
};
```

## Protocolo de comunicación

### Estructura del paquete

```cpp
#pragma pack(push, 1)
struct PacketHeader {
    uint8_t protocol_version = 7;
    uint8_t packet_type;          // 0: input, 1: snapshot, 2: action, 3: system
    uint16_t sequence;            // packet sequence number
    uint16_t ack;                 // last received sequence
    uint16_t ack_bitfield;        // which packets before ack were received
    uint32_t crc32;               // packet integrity check
};
#pragma pack(pop)

enum class PacketType : uint8_t {
    INPUT = 0,
    SNAPSHOT = 1,
    ACTION = 2,      // single actions: shoot, jump, reload
    SYSTEM = 3,      // connection, lobby, heartbeat
    CHAT = 4
};
```
