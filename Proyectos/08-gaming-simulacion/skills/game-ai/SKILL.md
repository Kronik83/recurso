---
name: Game AI
description: Behavior trees, state machines, pathfinding (A*), GOAP, utility AI, crowd simulation, perception systems y machine learning para NPCs inteligentes en juegos y simulaciones.
---

# Game AI

## Descripción general

La inteligencia artificial en juegos abarca desde comportamientos simples (patrullar, perseguir) hasta sistemas complejos de toma de decisiones (GOAP, Utility AI). Este skill cubre la implementación de sistemas de AI eficientes y creíbles para NPCs, con énfasis en rendimiento, modularidad y comportamientos emergentes.

## Behavior Trees (BT)

### Estructura de un Behavior Tree

```
Root
├── Selector (Paralelo) — Estrategia de combate
│   ├── Sequence — Atacar
│   │   ├── Condition: ¿Enemigo en rango?
│   │   ├── Condition: ¿Arma lista?
│   │   └── Action: Disparar
│   ├── Sequence — Flanquear
│   │   ├── Action: Calcular punto de flanqueo
│   │   ├── Action: Moverse a punto
│   │   └── Action: Atacar desde cobertura
│   └── Sequence — Buscar cobertura
│       ├── Action: Buscar cobertura cercana
│       └── Action: Moverse a cobertura
└── Sequence — Comportamiento base
    ├── Condition: ¿Salud < 20%?
    ├── Action: Huir
    └── Action: Usar poción
```

### Implementación de nodos BT

```cpp
// Nodo base
class BTNode {
public:
    enum class Status { SUCCESS, FAILURE, RUNNING };
    virtual Status execute(Blackboard& bb, float dt) = 0;
    virtual void reset() {}
    virtual ~BTNode() = default;
};

// Nodo Action
class BTAction : public BTNode {
public:
    using ActionFn = std::function<Status(Blackboard&, float)>;
    explicit BTAction(ActionFn fn) : m_fn(fn) {}
    Status execute(Blackboard& bb, float dt) override {
        return m_fn(bb, dt);
    }
private:
    ActionFn m_fn;
};

// Nodo Condition
class BTCondition : public BTNode {
public:
    using ConditionFn = std::function<bool(Blackboard&)>;
    explicit BTCondition(ConditionFn fn) : m_fn(fn) {}
    Status execute(Blackboard& bb, float) override {
        return m_fn(bb) ? Status::SUCCESS : Status::FAILURE;
    }
private:
    ConditionFn m_fn;
};

// Selector (OR lógico)
class BTSelector : public BTNode {
public:
    void addChild(std::unique_ptr<BTNode> child) {
        m_children.push_back(std::move(child));
    }
    Status execute(Blackboard& bb, float dt) override {
        for (auto& child : m_children) {
            Status s = child->execute(bb, dt);
            if (s != Status::FAILURE) return s;
        }
        return Status::FAILURE;
    }
private:
    std::vector<std::unique_ptr<BTNode>> m_children;
};

// Sequence (AND lógico)
class BTSequence : public BTNode {
public:
    void addChild(std::unique_ptr<BTNode> child) {
        m_children.push_back(std::move(child));
    }
    Status execute(Blackboard& bb, float dt) override {
        for (auto& child : m_children) {
            Status s = child->execute(bb, dt);
            if (s != Status::SUCCESS) return s;
        }
        return Status::SUCCESS;
    }
private:
    std::vector<std::unique_ptr<BTNode>> m_children;
};
```

### Decoradores comunes

```cpp
// Repetir N veces
class BTRepeater : public BTDecorator {
    int m_count, m_max;
    Status execute(Blackboard& bb, float dt) override {
        for (int i = 0; i < m_max; i++) {
            if (m_child->execute(bb, dt) == Status::FAILURE)
                return Status::FAILURE;
        }
        return Status::SUCCESS;
    }
};

// Timeout
class BTTimeout : public BTDecorator {
    float m_timeout, m_elapsed;
    Status execute(Blackboard& bb, float dt) override {
        m_elapsed += dt;
        if (m_elapsed >= m_timeout) return Status::FAILURE;
        return m_child->execute(bb, dt);
    }
};
```

## Pathfinding (A*)

### Implementación A* optimizada

```cpp
struct Vec2i { int x, z; };
struct Node {
    Vec2i pos;
    float g, h, f;  // g: cost from start, h: heuristic, f: g + h
    Node* parent;
    bool walkable;
};

class AStar {
public:
    std::vector<Vec2i> findPath(Vec2i start, Vec2i end, Grid& grid) {
        auto cmp = [](Node* a, Node* b) { return a->f > b->f; };
        std::priority_queue<Node*, std::vector<Node*>, decltype(cmp)> open(cmp);
        std::unordered_set<Vec2i> closed;

        Node* startNode = grid.getNode(start);
        startNode->g = 0;
        startNode->h = heuristic(start, end);
        startNode->f = startNode->h;
        open.push(startNode);

        while (!open.empty()) {
            Node* current = open.top(); open.pop();
            if (current->pos == end) return reconstructPath(current);

            closed.insert(current->pos);
            for (auto& neighbor : grid.getNeighbors(current->pos)) {
                if (closed.count(neighbor.pos)) continue;
                if (!neighbor.walkable) continue;

                float tentativeG = current->g + 1.0f; // uniform cost
                Node* node = grid.getNode(neighbor.pos);
                if (tentativeG < node->g) {
                    node->parent = current;
                    node->g = tentativeG;
                    node->h = heuristic(neighbor.pos, end);
                    node->f = node->g + node->h;
                    open.push(node);
                }
            }
        }
        return {}; // No path found
    }

private:
    float heuristic(Vec2i a, Vec2i b) {
        // Octile distance (8-directional)
        int dx = std::abs(a.x - b.x);
        int dz = std::abs(a.z - b.z);
        return std::max(dx, dz) + 0.414f * std::min(dx, dz);
    }

    std::vector<Vec2i> reconstructPath(Node* end) {
        std::vector<Vec2i> path;
        for (Node* n = end; n; n = n->parent)
            path.push_back(n->pos);
        std::reverse(path.begin(), path.end());
        return path;
    }
};
```

### Optimizaciones de pathfinding
- **Jump Point Search (JPS)**: Acelera A* en grids uniformes
- **Hierarchical A* (HAA*)**: Pathfinding multinivel para mundos grandes
- **Dynamic A* (D*)**: Replanificación eficiente en entornos dinámicos
- **Path smoothing**: Catmull-Rom splines o funnel algorithm para caminos suaves
- **Path caching**: Cachear caminos frecuentes con LRU

## NavMesh (Recast/Detour)

### Generación de navmesh

```cpp
class NavMeshBuilder {
public:
    void build(const std::vector<Mesh>& levelMeshes) {
        rcContext ctx;
        rcConfig cfg;
        cfg.cs = 0.2f;   // cell size
        cfg.ch = 0.2f;   // cell height
        cfg.walkableSlopeAngle = 45.0f;
        cfg.walkableHeight = 2.0f;
        cfg.walkableClimb = 0.5f;
        cfg.walkableRadius = 0.5f;
        cfg.maxEdgeLen = 12.0f;
        cfg.maxSimplificationError = 1.3f;
        cfg.minRegionArea = 8.0f;
        cfg.mergeRegionArea = 20.0f;

        // Rasterización de geometría
        rcHeightfield* solid = rcAllocHeightfield();
        rcCreateHeightfield(&ctx, *solid, cfg.bmin, cfg.bmax, cfg.cs, cfg.ch);
        for (auto& mesh : levelMeshes)
            rcRasterizeTriangles(&ctx, mesh.verts, mesh.tris, *solid, cfg);

        // Filter walkable areas
        rcFilterLowHangingWalkableObstacles(&ctx, cfg.walkableClimb, *solid);
        rcFilterWalkableLowHeightSpans(&ctx, cfg.walkableHeight, *solid);

        // Region partitioning
        rcCompactHeightfield* chf = rcAllocCompactHeightfield();
        rcBuildCompactHeightfield(&ctx, cfg.walkableHeight, cfg.walkableClimb, *solid, *chf);

        // Generate contours, polymesh, detail mesh
        rcContourSet* cset = rcAllocContourSet();
        rcBuildContours(&ctx, *chf, cfg.maxSimplificationError, cfg.maxEdgeLen, *cset);

        rcPolyMesh* pmesh = rcAllocPolyMesh();
        rcBuildPolyMesh(&ctx, *cset, cfg.maxVertsPerPoly, *pmesh);

        rcPolyMeshDetail* dmesh = rcAllocPolyMeshDetail();
        rcBuildPolyMeshDetail(&ctx, *pmesh, *chf, cfg.detailSampleDist, cfg.detailSampleMaxError, *dmesh);

        m_navMesh = dtAllocNavMesh();
        m_navMesh->init(pmesh);
    }

    dtNavMesh* getNavMesh() { return m_navMesh; }

private:
    dtNavMesh* m_navMesh = nullptr;
};
```

## GOAP (Goal-Oriented Action Planning)

### Implementación básica

```cpp
struct GOAPAction {
    std::string name;
    float cost;
    std::map<std::string, bool> preconditions;
    std::map<std::string, bool> effects;
    std::function<bool(Blackboard&)> perform;
};

class GOAPPlanner {
public:
    std::vector<GOAPAction> plan(
        std::map<std::string, bool>& worldState,
        std::map<std::string, bool>& goalState,
        std::vector<GOAPAction>& actions)
    {
        // A* search over action space
        struct Node {
            std::map<std::string, bool> state;
            std::vector<GOAPAction> actions;
            float cost = 0;
        };

        auto cmp = [](const Node& a, const Node& b) { return a.cost > b.cost; };
        std::priority_queue<Node, std::vector<Node>, decltype(cmp)> frontier(cmp);
        frontier.push({worldState, {}, 0});

        while (!frontier.empty()) {
            Node current = frontier.top(); frontier.pop();

            if (goalReached(current.state, goalState))
                return current.actions;

            for (auto& action : actions) {
                if (!preconditionsMet(current.state, action.preconditions))
                    continue;

                Node next = current;
                next.cost += action.cost;
                for (auto& [key, val] : action.effects)
                    next.state[key] = val;
                next.actions.push_back(action);
                frontier.push(next);
            }
        }
        return {}; // No plan found
    }

private:
    bool goalReached(const std::map<std::string, bool>& state,
                     const std::map<std::string, bool>& goal) {
        for (auto& [key, val] : goal)
            if (state.count(key) && state.at(key) != val)
                return false;
        return true;
    }

    bool preconditionsMet(const std::map<std::string, bool>& state,
                          const std::map<std::string, bool>& pre) {
        for (auto& [key, val] : pre)
            if (state.count(key) && state.at(key) != val)
                return false;
        return true;
    }
};
```

## Crowd Simulation (ORCA)

```cpp
struct Agent {
    Vec2 position;
    Vec2 velocity;
    Vec2 preferredVelocity;
    float radius;
    float maxSpeed;
    float neighborDist;
};

class ORCASimulator {
public:
    void computeVelocities(std::vector<Agent>& agents, float dt) {
        for (auto& agent : agents) {
            Vec2 orcaVelocity = agent.preferredVelocity;

            for (auto& other : agents) {
                if (&agent == &other) continue;

                // VO (Velocity Obstacle) calculation
                Vec2 relPos = other.position - agent.position;
                Vec2 relVel = agent.velocity - other.velocity;
                float combinedR = agent.radius + other.radius;

                // If collision would occur within time horizon
                if (willCollide(agent, other, 2.0f)) {
                    // Compute ORCA constraint
                    Line orcaLine;
                    float angle = std::atan2(relPos.y, relPos.x);
                    Vec2 direction = {std::cos(angle), std::sin(angle)};
                    orcaLine.point = other.velocity + direction * combinedR / 2.0f;
                    orcaLine.direction = {-direction.y, direction.x};

                    // Project preferred velocity onto constraint
                    orcaVelocity = projectOnConstraint(orcaVelocity, orcaLine);
                }
            }

            // Clamp to max speed
            if (length(orcaVelocity) > agent.maxSpeed)
                orcaVelocity = normalize(orcaVelocity) * agent.maxSpeed;

            agent.velocity = orcaVelocity;
        }
    }

private:
    struct Line {
        Vec2 point;
        Vec2 direction; // normalized
    };

    Vec2 projectOnConstraint(Vec2 v, const Line& l) {
        float t = dot(v - l.point, l.direction);
        return l.point + l.direction * std::max(t, 0.0f);
    }

    bool willCollide(const Agent& a, const Agent& b, float horizon) {
        Vec2 relPos = b.position - a.position;
        Vec2 relVel = a.velocity - b.velocity;
        float combinedR = a.radius + b.radius;
        // Simple check: if distance at closest approach < combined radius
        float tc = -dot(relPos, relVel) / dot(relVel, relVel);
        tc = std::clamp(tc, 0.0f, horizon);
        Vec2 closest = relPos + relVel * tc;
        return length(closest) < combinedR;
    }
};
```

## Perception System

```cpp
struct PerceptionStimulus {
    enum Type { VISUAL, AUDIO, DAMAGE, PROXIMITY };
    Type type;
    Vec3 position;
    Entity source;
    float intensity;
    float timestamp;
};

class PerceptionSystem {
public:
    void update(Blackboard& bb, float dt) {
        auto& stimuli = bb.get<std::vector<PerceptionStimulus>>("stimuli");
        auto& memory = bb.get<std::vector<MemoryRecord>>("memory");

        // Process new stimuli
        for (auto& s : stimuli) {
            if (s.type == VISUAL && canSee(bb, s)) {
                memory.push_back({s.source, s.position, s.timestamp, 1.0f});
            } else if (s.type == AUDIO) {
                float dist = distance(bb.getPosition(), s.position);
                if (dist < s.intensity * 10.0f) {
                    memory.push_back({s.source, s.position, s.timestamp, 0.5f});
                }
            } else if (s.type == DAMAGE) {
                memory.push_back({s.source, s.position, s.timestamp, 1.0f});
                bb.set("last_attacker", s.source);
            }
        }

        // Decay memory
        for (auto& m : memory) {
            float age = dt - (m.timestamp - s.timestamp);
            m.confidence = std::max(0.0f, m.confidence - age * 0.1f);
        }
        memory.erase(std::remove_if(memory.begin(), memory.end(),
            [](auto& m) { return m.confidence <= 0; }), memory.end());

        stimuli.clear();
    }

private:
    bool canSee(Blackboard& bb, const PerceptionStimulus& s) {
        Vec3 npcPos = bb.getPosition();
        Vec3 dirToTarget = normalize(s.position - npcPos);
        float dot = dot(bb.getForward(), dirToTarget);

        // Field of view check
        if (dot < std::cos(bb.getFOV() * 0.5f))
            return false;

        // Distance check
        float dist = distance(npcPos, s.position);
        if (dist > bb.getSightRange())
            return false;

        // Line of sight (raycast)
        return !raycast(npcPos, s.position).hit;
    }
};
```

## Utility AI

```cpp
struct Consideration {
    std::string name;
    std::function<float(Blackboard&)> score; // 0.0 - 1.0
    float weight = 1.0f;
    CurveType curve = CurveType::LINEAR;
};

struct UtilityAction {
    std::string name;
    std::vector<Consideration> considerations;
    std::function<void(Blackboard&)> execute;
    float cooldown = 0;
    float lastExecuted = -999;

    float evaluate(Blackboard& bb) {
        float score = 1.0f;
        for (auto& c : considerations) {
            float s = c.score(bb);
            s = applyCurve(s, c.curve);
            score *= s * c.weight;
        }
        return score;
    }
};

class UtilitySelector {
public:
    UtilityAction* selectBest(std::vector<UtilityAction>& actions, Blackboard& bb) {
        float bestScore = -1;
        UtilityAction* best = nullptr;
        for (auto& action : actions) {
            if (bb.time - action.lastExecuted < action.cooldown)
                continue;
            float score = action.evaluate(bb);
            if (score > bestScore) {
                bestScore = score;
                best = &action;
            }
        }
        return best;
    }
};
```
