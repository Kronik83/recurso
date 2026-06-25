---
name: Game Optimization
description: Técnicas de optimización para motores de juego: profiling, LODs, occlusion culling, batching, memory management, GPU-driven rendering, job systems y data-oriented design.
---

# Game Optimization

## Descripción general

La optimización es crítica en el desarrollo de juegos para garantizar experiencias fluidas en hardware limitado. Este skill cubre técnicas de profiling, optimización de CPU y GPU, gestión de memoria, y estrategias de data-oriented design para alcanzar y mantener los targets de rendimiento.

## Principios de optimización

1. **Mide antes de optimizar**: Nunca optimices sin datos de profiling
2. **El 90% del tiempo está en el 10% del código**: Enfócate en hot paths
3. **Cuestión de budget**: Establece budgets por sistema (render 16ms, physics 4ms, AI 2ms, etc.)
4. **Data-oriented design**: Organiza datos para caché, no para conveniencia del programador
5. **No hagas trabajo que no se vea**: Frustum culling, occlusion culling, LODs, off-screen updates

## Profiling

### Instrumentación con Tracy

```cpp
#include <tracy/Tracy.hpp>

void renderScene() {
    ZoneScoped;  // Auto-instrumenta la función

    {
        ZoneScopedN("ShadowMapPass");
        renderShadowMaps();
    }

    {
        ZoneScopedN("GeometryPass");
        renderGeometry();
    }

    {
        ZoneScopedN("PostProcess");
        applyBloom();
        applyToneMapping();
    }

    FrameMark;  // Marca fin de frame
}
```

### Métricas clave a monitorear

| Métrica | Target PC | Target Console | Target Mobile |
|---------|-----------|----------------|---------------|
| Frame Time | < 16.6ms (60 FPS) | < 33.3ms (30 FPS) | < 33.3ms (30 FPS) |
| CPU Time | < 10ms | < 15ms | < 20ms |
| GPU Time | < 14ms | < 28ms | < 30ms |
| Draw Calls | < 5000 | < 3000 | < 1000 |
| Triangles | < 5M | < 2M | < 500K |
| Video Memory | < 4GB | < 2GB | < 500MB |
| System Memory | < 8GB | < 4GB | < 2GB |
| Loading Time | < 10s | < 15s | < 20s |

## LODs (Level of Detail)

### Estrategia de LOD

```cpp
struct LODLevel {
    float distance;         // distancia mínima para este LOD
    MeshHandle mesh;
    float screenSize;       // porcentaje de pantalla para transición
};

struct LODGroup {
    std::vector<LODLevel> levels;
    float fadeDuration;     // tiempo de fade entre LODs (para dither)
    bool animateLOD;        // usar dither animation en vez de pop

    MeshHandle getLOD(float distance, float screenRatio) {
        for (auto& level : levels) {
            if (distance <= level.distance && screenRatio >= level.screenSize)
                return level.mesh;
        }
        return levels.back().mesh; // último LOD (más simple)
    }
};
```

### Generación automática de LODs

```cpp
class LODGenerator {
public:
    MeshHandle generateLOD(const Mesh& highRes, float reduction) {
        // Usar meshoptimizer para simplificación
        auto result = meshopt_simplify(
            highRes.vertices.data(), highRes.vertices.size(),
            highRes.indices.data(), highRes.indices.size(),
            sizeof(Vertex),
            highRes.indices.size() / 3 * reduction, // target index count
            0.01f // error tolerance
        );

        return meshManager.createMesh(result.vertices, result.indices);
    }

    void generateAllLODs(MeshHandle mesh, int levels = 3) {
        LODGroup group;
        float reductions[] = {0.0f, 0.5f, 0.75f, 0.9f}; // 0%, 50%, 75%, 90%
        float distances[] = {0, 20, 50, 100};

        for (int i = 0; i < levels; i++) {
            MeshHandle lod = (i == 0) ? mesh : generateLOD(getMesh(mesh), reductions[i]);
            group.levels.push_back({distances[i], lod, 1.0f - i * 0.25f});
        }

        meshManager.setLODGroup(mesh, group);
    }
};
```

## Occlusion Culling

### Hardware Occlusion Queries

```cpp
class OcclusionCuller {
public:
    void beginFrame() {
        m_visible.clear();
        m_queryPool.reset();
    }

    void testVisibility(const AABB& bounds, EntityId entity) {
        // Occlusion query
        GLuint query;
        glGenQueries(1, &query);
        glBeginQuery(GL_SAMPLES_PASSED, query);

        // Draw bounding box as cheap proxy
        drawBounds(bounds);

        glEndQuery(GL_SAMPLES_PASSED);
        m_pendingQueries.push({query, entity});
    }

    void processResults() {
        for (auto& [query, entity] : m_pendingQueries) {
            GLuint samplesPassed;
            glGetQueryObjectuiv(query, GL_QUERY_RESULT, &samplesPassed);
            if (samplesPassed > 0) {
                m_visible.push_back(entity);
            }
            glDeleteQueries(1, &query);
        }
        m_pendingQueries.clear();
    }

    bool isVisible(EntityId entity) {
        return std::find(m_visible.begin(), m_visible.end(), entity) != m_visible.end();
    }

private:
    std::vector<EntityId> m_visible;
    std::queue<std::pair<GLuint, EntityId>> m_pendingQueries;
    QueryPool m_queryPool;
};
```

### Potentially Visible Set (PVS)

```cpp
class PVSSystem {
public:
    void precompute(const Scene& scene) {
        // Divide scene into cells (portals, rooms)
        auto cells = partitionIntoCells(scene);

        // For each cell, compute which other cells are visible
        for (auto& cell : cells) {
            m_pvs[cell.id] = computeVisibility(cell, cells);
        }
    }

    const std::vector<CellId>& getVisibleCells(CellId currentCell) {
        return m_pvs[currentCell];
    }

private:
    std::unordered_map<CellId, std::vector<CellId>> m_pvs;

    std::vector<CellId> computeVisibility(const Cell& cell,
                                           const std::vector<Cell>& allCells) {
        std::vector<CellId> visible;
        for (auto& other : allCells) {
            if (cell.id == other.id) {
                visible.push_back(other.id);
                continue;
            }

            // Check if any portal between cells is visible
            for (auto& portal : cell.portals) {
                if (frustumIntersects(portal, other.bounds)) {
                    visible.push_back(other.id);
                    break;
                }
            }
        }
        return visible;
    }
};
```

## GPU-Driven Rendering

### Indirect Draw

```cpp
struct DrawElementsIndirectCommand {
    uint32_t indexCount;
    uint32_t instanceCount;
    uint32_t firstIndex;
    uint32_t vertexOffset;
    uint32_t firstInstance;
};

class GPUCulling {
public:
    void cullAndDraw(const std::vector<MeshInstance>& instances) {
        // Upload instance data to GPU
        StructuredBuffer<InstanceData> instanceBuffer(instances);
        StructuredBuffer<AABB> boundsBuffer(computeBounds(instances));

        // Compute shader: frustum + occlusion culling
        // Output: visible instance indices to AppendBuffer
        m_computeShader->dispatch(
            instances.size() / 64, 1, 1,
            {
                {"InstanceData", instanceBuffer},
                {"Bounds", boundsBuffer},
                {"VisibleIndices", m_visibleIndicesBuffer},
                {"Frustum", m_frustumBuffer},
                {"DepthTexture", m_depthTexture}
            }
        );

        // Indirect draw buffer
        m_indirectBuffer->clear();
        m_computeShader->dispatchBuildIndirect(
            m_visibleIndicesBuffer, m_indirectBuffer
        );

        // GPU-driven draw
        glMultiDrawElementsIndirect(
            GL_TRIANGLES,
            GL_UNSIGNED_INT,
            m_indirectBuffer->getPtr(),
            m_indirectBuffer->getCount(),
            0
        );
    }

private:
    StructuredBuffer<DrawElementsIndirectCommand> m_indirectBuffer;
    StructuredBuffer<uint32_t> m_visibleIndicesBuffer;
    StructuredBuffer<vec4> m_frustumBuffer;
    TextureHandle m_depthTexture;
    ComputeShaderHandle m_computeShader;
};
```

## Batching

### Static Batching

```cpp
class StaticBatcher {
public:
    void addMesh(const Mesh& mesh, const Mat4& transform) {
        m_instances.push_back({mesh, transform});
    }

    BatchedMesh batch() {
        // Merge all meshes into one vertex/index buffer
        std::vector<Vertex> allVerts;
        std::vector<uint32_t> allIndices;
        uint32_t baseVertex = 0;

        for (auto& [mesh, transform] : m_instances) {
            uint32_t baseIndex = allVerts.size();
            for (auto& v : mesh.vertices) {
                Vertex transformed = v;
                transformed.position = transform * v.position;
                allVerts.push_back(transformed);
            }
            for (auto& i : mesh.indices) {
                allIndices.push_back(i + baseIndex);
            }
        }

        return createGPUMesh(allVerts, allIndices);
    }
};
```

### Dynamic Batching (SRP Batcher)

```cpp
class SRPBatcher {
public:
    void render(const std::vector<RenderObject>& objects) {
        // Batch by material (SRP Batcher)
        std::sort(objects.begin(), objects.end(),
            [](auto& a, auto& b) { return a.material < b.material; });

        MaterialHandle currentMaterial = nullptr;
        std::vector<Mat4> instanceData;

        for (auto& obj : objects) {
            if (obj.material != currentMaterial) {
                // Flush current batch
                if (!instanceData.empty()) {
                    flushBatch(currentMaterial, instanceData);
                    instanceData.clear();
                }
                currentMaterial = obj.material;
                currentMaterial->bind();
            }
            instanceData.push_back(obj.transform);
        }

        // Flush last batch
        if (!instanceData.empty())
            flushBatch(currentMaterial, instanceData);
    }

private:
    void flushBatch(MaterialHandle material,
                    const std::vector<Mat4>& transforms) {
        // Update GPU buffer with instance transforms
        m_instanceBuffer->update(transforms);
        material->setBuffer("InstanceData", m_instanceBuffer);

        // Draw instanced
        glDrawElementsInstanced(
            GL_TRIANGLES,
            material->getIndexCount(),
            GL_UNSIGNED_INT,
            0,
            transforms.size()
        );
    }

    StructuredBuffer<Mat4> m_instanceBuffer;
};
```

## Memory Management

### Object Pooling

```cpp
template<typename T>
class ObjectPool {
public:
    template<typename... Args>
    T* acquire(Args&&... args) {
        if (!m_freeList.empty()) {
            T* obj = m_freeList.back();
            m_freeList.pop_back();
            new (obj) T(std::forward<Args>(args)...);
            return obj;
        }

        // Allocate new block
        if (m_blocks.empty() || m_blocks.back().size() == BLOCK_SIZE) {
            m_blocks.emplace_back();
            m_blocks.back().resize(BLOCK_SIZE);
        }

        auto& block = m_blocks.back();
        size_t idx = m_nextIndex++;
        T* obj = &block[idx];
        new (obj) T(std::forward<Args>(args)...);
        return obj;
    }

    void release(T* obj) {
        obj->~T();
        std::memset(obj, 0, sizeof(T)); // Clear memory
        m_freeList.push_back(obj);
    }

private:
    static constexpr size_t BLOCK_SIZE = 4096;
    std::vector<std::array<T, BLOCK_SIZE>> m_blocks;
    std::vector<T*> m_freeList;
    size_t m_nextIndex = 0;
};
```

### Custom Allocators

```cpp
class StackAllocator {
public:
    StackAllocator(size_t size) : m_size(size) {
        m_buffer = malloc(size);
        m_offset = 0;
    }

    template<typename T>
    T* allocate(size_t count = 1) {
        size_t bytes = sizeof(T) * count;
        // Align to 16 bytes
        size_t aligned = (m_offset + 15) & ~15;
        if (aligned + bytes > m_size) return nullptr;

        m_offset = aligned + bytes;
        return reinterpret_cast<T*>(static_cast<char*>(m_buffer) + aligned);
    }

    void reset() { m_offset = 0; }
    void free() { free(m_buffer); }

private:
    void* m_buffer;
    size_t m_size;
    size_t m_offset = 0;
};

class FrameAllocator : public StackAllocator {
public:
    FrameAllocator(size_t size) : StackAllocator(size) {}

    void beginFrame() { m_frameOffset = m_offset; }
    void endFrame() { m_offset = m_frameOffset; }

private:
    size_t m_frameOffset = 0;
};
```

## Data-Oriented Design

### Ejemplo: Sistema de partículas DOD

```cpp
// SOA (Struct of Arrays) en vez de AOS (Array of Structs)
struct ParticleSystem {
    std::vector<Vec3> positions;
    std::vector<Vec3> velocities;
    std::vector<float> lifetimes;
    std::vector<float> maxLifetimes;
    std::vector<uint32_t> alive;      // indices of alive particles
    uint32_t count;
};

// Procesamiento en lotes con SIMD
void updateParticles(ParticleSystem& ps, float dt) {
    #pragma omp parallel for simd
    for (int i = 0; i < ps.count; i++) {
        ps.positions[i] += ps.velocities[i] * dt;
        ps.velocities[i].y += -9.81f * dt; // gravity
        ps.lifetimes[i] += dt;

        if (ps.lifetimes[i] >= ps.maxLifetimes[i]) {
            // Mark for removal
            ps.lifetimes[i] = -1.0f;
        }
    }

    // Compact alive particles
    size_t writeIdx = 0;
    for (size_t readIdx = 0; readIdx < ps.count; readIdx++) {
        if (ps.lifetimes[readIdx] >= 0) {
            if (writeIdx != readIdx) {
                ps.positions[writeIdx] = ps.positions[readIdx];
                ps.velocities[writeIdx] = ps.velocities[readIdx];
                ps.lifetimes[writeIdx] = ps.lifetimes[readIdx];
                ps.maxLifetimes[writeIdx] = ps.maxLifetimes[readIdx];
            }
            writeIdx++;
        }
    }
    ps.count = writeIdx;
}
```

## Job System

```cpp
class JobSystem {
public:
    struct Job {
        std::function<void()> task;
        std::atomic<int>* dependencyCounter = nullptr;
    };

    JobSystem() {
        unsigned numThreads = std::thread::hardware_concurrency() - 1;
        for (unsigned i = 0; i < numThreads; i++) {
            m_threads.emplace_back([this] { workerLoop(); });
        }
    }

    void schedule(Job job) {
        std::lock_guard lock(m_mutex);
        m_queue.push(std::move(job));
        m_cv.notify_one();
    }

    void waitForAll() {
        std::unique_lock lock(m_mutex);
        m_cvDone.wait(lock, [this] {
            return m_queue.empty() && m_activeJobs == 0;
        });
    }

private:
    void workerLoop() {
        while (true) {
            Job job;
            {
                std::unique_lock lock(m_mutex);
                m_cv.wait(lock, [this] {
                    return !m_queue.empty() || m_shutdown;
                });
                if (m_shutdown && m_queue.empty()) return;
                job = std::move(m_queue.front());
                m_queue.pop();
                m_activeJobs++;
            }

            job.task();

            if (job.dependencyCounter)
                job.dependencyCounter->fetch_sub(1);

            m_activeJobs--;
            m_cvDone.notify_one();
        }
    }

    std::queue<Job> m_queue;
    std::vector<std::thread> m_threads;
    std::mutex m_mutex;
    std::condition_variable m_cv, m_cvDone;
    std::atomic<int> m_activeJobs{0};
    bool m_shutdown = false;
};
```

## Checklist de optimización

### Pre-commit
- [ ] No hay allocaciones en hot paths (update, render)
- [ ] No se usan Find/GetComponent en Update
- [ ] Los objetos se agrupan por material
- [ ] Objetos estáticos tienen StaticBatching
- [ ] LODs configurados para todos los meshes importantes

### Pre-release
- [ ] Profiling complete en target hardware (60 FPS sostenido)
- [ ] No memory leaks en sesiones de 2h+
- [ ] Tiempo de carga < objetivo por plataforma
- [ ] Compresión de texturas y audio aplicada
- [ ] Shader variants stripped
