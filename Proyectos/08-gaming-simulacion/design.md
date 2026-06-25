# Design Document — Plataforma Gaming / Simulación

## Visión del motor de juego/simulación

Motor modular de alto rendimiento para juegos y simulaciones 3D con capacidades de renderizado PBR, físicas realistas, AI de NPCs, multijugador en red y mundos persistentes. Diseñado para escalar desde simulaciones científicas hasta juegos AAA, con énfasis en eficiencia, extensibilidad y facilidad de uso para desarrolladores.

## Arquitectura general

```
┌─────────────────────────────────────────────────────────────────┐
│                         Application Layer                       │
│  Game Logic  │  Simulation  │  Tools  │  UI/HUD  │  Console     │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────────┐
│                         Core Engine                              │
│  Entity Component System (ECS)  │  Scene Graph  │  Asset Manager │
│  Serialization │  Console/Dev  │  Profiler  │  Job System        │
└───┬───────┬─────────┬────────┬─────────┬─────────┬─────────┬─────┘
    │       │         │        │         │         │         │
┌───▼───┐ ┌─▼─────┐ ┌─▼────┐ ┌─▼─────┐ ┌─▼────┐  ┌─▼────┐ ┌─▼────┐
│Render │ │Physics│ │Audio │ │Network│ │  AI  │  │Anim. │ │Input │
│System │ │System │ │System│ │System │ │System│  │System│ │System│
└───┬───┘ └──┬────┘ └──┬───┘ └───┬───┘ └──┬───┘  └──┬───┘ └──┬───┘
    │        │         │         │        │         │        │
┌───▼───┐  ┌─▼────┐    │    ┌────▼────┐  ┌─▼──────┐ │    ┌───▼────┐
│Vulkan │  │Bullet│    │    │WebSocket│  │Recast  │ │    │Keyboard│
│DirectX│  │PhysX │    │    │+ TCP    │  │NavMesh │ │    │Gamepad │
│Metal  │  │Custom│    │    │Rollback │  │Behavior│ │    │Touch   │
└───────┘  └──────┘    │    │Netcode  │  │Trees   │ │    └────────┘
                       │    └─────────┘  └────────┘ │
                       │                            │
                  ┌────▼────┐                 ┌─────▼────┐
                  │OpenAL   │                 │Animation │
                  │FMOD     │                 │Graph, IK │
                  │Wwise    │                 │Blend     │
                  └─────────┘                 └──────────┘
```

## Game loop

```
                    ┌────────────────────────────────┐
                    │         Begin Frame            │
                    │  - ProcessInput()              │
                    │  - Fetch network state         │
                    └────────────┬───────────────────┘
                                 │
                    ┌────────────▼───────────────────┐
                    │         Update (fixed timestep)│
                    │  - Physics: 1/60s substeps     │
                    │  - AI behavior trees           │
                    │  - Animation state machines    │
                    │  - Network send/receive        │
                    │  - Game logic (ECS systems)    │
                    └────────────┬───────────────────┘
                                 │
                    ┌────────────▼───────────────────┐
                    │         Render                 │
                    │  - Frustum culling             │
                    │  - Occlusion culling           │
                    │  - Batch & draw                │
                    │  - Post-processing             │
                    │  - UI overlay                  │
                    └────────────┬───────────────────┘
                                 │
                    ┌────────────▼───────────────────┐
                    │         Present                │
                    │  - Swap buffers                │
                    │  - VSync / Frame cap           │
                    └────────────────────────────────┘
```

### Timestep management

```cpp
double fixed_timestep = 1.0 / 60.0;
double accumulator = 0.0;

while (running) {
    double deltaTime = getDeltaTime();
    accumulator += deltaTime;

    // Input siempre se procesa fresco
    processInput();

    // Físicas y actualizaciones a timestep fijo
    while (accumulator >= fixed_timestep) {
        physicsUpdate(fixed_timestep);
        aiUpdate(fixed_timestep);
        networkUpdate(fixed_timestep);
        gameLogicUpdate(fixed_timestep);
        accumulator -= fixed_timestep;
    }

    // Interpolación para render suave
    float alpha = accumulator / fixed_timestep;
    interpolate(alpha);

    render();
    present();
}
```

## Sistema de entidades y componentes (ECS)

### Arquitectura ECS

```cpp
// Componentes son datos planos (PODs)
struct TransformComponent {
    vec3 position;
    quat rotation;
    vec3 scale;
};

struct PhysicsComponent {
    vec3 velocity;
    vec3 acceleration;
    float mass;
    bool isKinematic;
};

struct RenderComponent {
    MeshHandle mesh;
    MaterialHandle material;
    bool castShadows;
};

struct HealthComponent {
    float current;
    float max;
};

struct AIComponent {
    BehaviorTreeHandle behaviorTree;
    Blackboard blackboard;
    float detectionRadius;
};

// Sistemas procesan componentes
class PhysicsSystem : public System {
    void update(float dt) override {
        for (auto& entity : entities.with<TransformComponent, PhysicsComponent>()) {
            auto& physics = entity.get<PhysicsComponent>();
            auto& transform = entity.get<TransformComponent>();

            physics.velocity += physics.acceleration * dt;
            transform.position += physics.velocity * dt;

            // Aplicar física simplificada
            physics.acceleration = vec3(0, -9.81f, 0);  // gravity
        }
    }
};
```

### Ventajas del ECS
- **Cache coherence**: Los componentes del mismo tipo están contiguos en memoria
- **Flexibilidad**: Composición sobre herencia, entidades son solo IDs
- **Paralelismo**: Sistemas pueden correr en múltiples hilos sin conflictos
- **Data-oriented design**: Datos organizados para rendimiento del caché CPU

## Modelo de datos de persistencia

### Perfil de jugador
```yaml
player_profile:
  id: uuid
  username: string
  created_at: datetime
  last_login: datetime
  playtime: duration
  statistics:
    kills: int
    deaths: int
    wins: int
    losses: int
    score: float
    xp: int
    level: int
  inventory:
    - item_id: uuid
      quantity: int
      slot: int
    - item_id: uuid
      quantity: int
      slot: int
  achievements: [achievement_id]
  settings:
    graphics_preset: string    # low, medium, high, ultra
    resolution: [int, int]
    volume_master: float
    volume_sfx: float
    volume_music: float
    keybindings: {action: key}
```

### Estado de mundo persistente
```yaml
world_state:
  world_id: uuid
  timestamp: datetime
  snapshot_version: int
  entities:
    - entity_id: uuid
      archetype: string
      transform:
        position: [float, float, float]
        rotation: [float, float, float, float]
        scale: [float, float, float]
      components:
        physics: {velocity: ..., ...}
        health: {current: 100, max: 100}
        container: {items: [...]}
    - entity_id: uuid
      ...
  global_state:
    time_of_day: float
    weather: string
    events_active: [event_id]
```

## Estrategia de networking y sincronización

### Modelo de autoridad

| Aspecto | Autoridad | Método |
|---------|-----------|--------|
| Posición del jugador | Server | Predicción cliente + reconciliación |
| Acciones de gameplay | Server | Server validates, client executes |
| Animaciones | Client | Server no necesita animaciones exactas |
| Físicas de objetos | Server | Simulación server-side |
| Spawn de items | Server | Autoridad total del servidor |
| Cosméticos | Client | Solo visual, no afecta gameplay |
| Chat | Server | Broadcast server → clients |

### Protocolo de comunicación

```
Cliente → Servidor: Input Frame (Nº de frame, inputs del jugador)
Servidor → Cliente: Snapshot (Nº de frame, estados confirmados)

# Compresión delta
Si Nth frame → enviar snapshot completo
Si N+1 frame → enviar solo cambios respecto a snapshot N

# Estructura Snapshot
struct Snapshot {
    uint32_t frame;
    uint32_t ack;
    uint16_t entity_count;
    EntityState entities[];  // delta compressed
    // ...
}
```

### Estrategia anti-trampas
- Server authority para todas las decisiones críticas
- Validación de inputs: límites de velocidad, ángulos, acciones por segundo
- Detección de aimbot: analizar ángulos de cámara, snap-to-target
- Anti-wallhack: occlusion checks server-side
- Reportes de jugadores y sistema de trust factor (similar a CS:GO)

## Pipeline de assets

```
Modelos (FBX/GLTF) → Procesador → Mallas optimizadas + LODs + Collision meshes
Texturas (PNG/EXR) → Compresor → BCn / ASTC + Mipmaps + Streaming
Animaciones (FBX)  → Compresor → Animation clips comprimidos + retargeting
Audio (WAV/OGG)    → Compresor → Vorbis/Opus + streaming para música
Shaders (HLSL/GLSL)→ Compilador → SPIR-V / DXIL + Variants stripping
```

### Convenciones de assets
- **Modelos**: unidades en metros, eje Y arriba, escala 1:1, pivotes en base
- **Texturas**: potencia de 2 (hasta 4096), albedo en sRGB, normales/ORM en linear
- **Animaciones**: 30 FPS para cinematicas, 15 FPS para fondos, 60 FPS para gameplay cercano
- **Audio**: 48kHz 16-bit, mono para SFX, stereo para ambiente, 5.1 para cinemáticas
- **Shaders**: unificados con macros de plataforma (#ifdef VULKAN, #ifdef METAL)

## Stack tecnológico

| Componente | Tecnología |
|------------|------------|
| Lenguaje principal | C++20, C# (Unity), Blueprint (Unreal) |
| Render | Vulkan 1.3, DirectX 12, Metal 3, WebGPU |
| Físicas | Bullet 3.x, PhysX 5.x, Custom (ECS-based) |
| Audio | FMOD Studio, Wwise, OpenAL Soft |
| Networking | WebSockets (Secure), TCP, UDP, ENet, SteamNetworkingSockets |
| AI | Custom BT/FSM, Recast/Detour (navmesh), ORCA (crowd) |
| Animación | Custom animation graph, IK (FABRIK/CCD) |
| Persistencia | Redis, PostgreSQL, MongoDB, LevelDB |
| CI/CD | Jenkins, GitHub Actions, Unreal Automation Tool |
| Profiling | RenderDoc, Unreal Insights, Unity Profiler, Tracy |
| Contenedores | Docker, Kubernetes (matchmaking, backend services) |
