# AGENTS.md — Plataforma Gaming / Simulación

## Reglas y directrices para agentes de IA

### Optimización de rendimiento (FPS, draw calls, LODs)
- Todo código de renderizado debe perfilarse con herramientas como RenderDoc, NVIDIA Nsight, Unreal Insights o Unity Profiler antes de ser aceptado.
- Mantener draw calls por debajo de los límites por plataforma: < 2000 para mobile, < 5000 para PC, < 10000 para consolas.
- Implementar LODs con al menos 3 niveles de detalle; la transición debe ser gradual (fade/dither) para evitar popping.
- Batchear objetos estáticos y dinámicos usando SRP Batcher (Unity) o Instanced Static Meshes (Unreal).
- Usar occlusion culling (PVS, portal-based, hardware occlusion queries) para reducir overdraw.
- Optimizar sombras: shadow cascades, resolution por distancia, contact shadows solo para objetos cercanos.
- Prohibir texturas sin comprimir; usar formatos de bloques (BCn, ASTC, ETC2 según plataforma).

### Programación de shaders y pipeline gráfico
- Los shaders deben usar el nivel de hardware objetivo (SM 5.0+ / Vulkan 1.2+ / Metal 2.0+).
- Preferir shaders basados en físicas (PBR) con inputs metálicos/roughness sobre aproximaciones empíricas.
- Implementar shader variants y stripping para reducir el tiempo de compilación y el tamaño del paquete.
- Usar compute shaders para efectos de post-procesado, partículas y simulaciones físicas masivas.
- Documentar el propósito de cada shader, sus inputs/outputs y las optimizaciones aplicadas.

### Físicas: colisiones, cinemáticas, partículas
- La detección de colisiones debe usar broad-phase (SAP/BVH) y narrow-phase (GJK/EPA) según complejidad.
- Usar capas de colisión para filtrar interacciones innecesarias (proyectiles no colisionan con otros proyectiles).
- Los sistemas de partículas deben usar GPU instancing y evitar partículas individuales en CPU.
- Para físicas cinemáticas, usar fixed timestep (1/60s o 1/120s) con interpolación para suavizar visual.
- Implementar sleep/wake de bodies rígidos para reducir cómputo de objetos en reposo.

### Networking: estado compartido, predicción, reconciliación
- La autoridad del servidor es obligatoria para todas las decisiones de gameplay críticas.
- Implementar predicción del cliente para movimiento y acciones del jugador; reconciliar con estado del servidor.
- Usar delta compression para reducir el ancho de banda; enviar solo cambios desde el último estado confirmado.
- Tolerancia a latencia con extrapolación y lag compensation para hitscan.
- El servidor debe tick a 30-60 Hz; los clientes pueden interpolar a la frecuencia de refresco de pantalla.
- Soporte para rollback netcode en juegos competitivos (GGPO-style).
- Prohibir enviar datos sensibles (contraseñas, tokens) por WebSocket sin TLS; toda comunicación debe ir por WSS.

### AI de NPCs: behavior trees, state machines, pathfinding
- Los behavior trees (BT) deben ser modulares: nodos de acción, condición, decorador, secuencia, selector.
- Implementar pathfinding con A* sobre navmesh generada por el sistema; soportar agentes de diferentes tamaños.
- Para multitud, usar crowd simulation (RVO/ORCA) con evasión de obstáculos local.
- Los state machines deben anidarse para comportamiento complejo (ej: patrullar → investigar → perseguir → atacar).
- La percepción de NPCs debe tener costo controlado: actualización por batches, LOD de AI, distancia de activación.
- Evitar CPU spikes en pathfinding: cachear caminos, actualizar por frames distribuidos, usar jobs/burst.

### Persistencia de mundo y perfiles de jugador
- El estado del mundo debe serializarse en formato binario eficiente (Protocol Buffers, FlatBuffers, MessagePack).
- Base de datos: Redis para caché y sesiones en tiempo real; PostgreSQL/MongoDB para persistencia duradera.
- Las partidas deben guardarse en snapshots periódicos con delta compression entre snapshots.
- Los perfiles de jugador incluyen: estadísticas, inventario, logros, configuración, progresión.
- Implementar sistema de backups automáticos y rollback de estado en caso de corrupción de datos.
- Cifrar datos sensibles del jugador en reposo (AES-256-GCM) y en tránsito (TLS 1.3).

### Animación: blending, IK, state machines
- Las animaciones deben usar blending por huesos con pesos normalizados para transiciones suaves.
- Implementar Inverse Kinematics (IK) bipedal para pies, manos y cabeza con FABRIK o CCD.
- Las state machines de animación deben soportar transiciones con blend times configurables.
- Usar animation retargeting para compartir animaciones entre personajes de diferentes proporciones.
- Para multitud, usar animation instancing (DOD) o GPU skinning para reducir overhead de CPU.
- Comprimir animaciones: curve compression, keyframe reduction, eliminación de canales redundantes.

### Convenciones de código y documentación
- C++: smart pointers, RAII, evitar new/delete directos, usar EASTL o std library.
- C#: async/await para operaciones I/O, LINQ con cuidado (GC pressure), structs para datos pequeños.
- Unity: usar ScriptableObjects para datos configurables, evitar Find/GetComponent en Update.
- Unreal: usar UProperties/UFunctions, GameplayAbilities, GameplayTags, evitar Blueprint noding lógico pesado.
- Documentar algoritmos con referencias académicas cuando aplique (ej: "RVO2 basado en paper de Berg et al. 2011").
- Cada sistema debe tener un diagrama de clases y un documento de diseño técnico en /docs.
