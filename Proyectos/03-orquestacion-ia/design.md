# Design Document: Sistema de Orquestación de IA / Multi-Agent

## Visión del Sistema Multi-Agente

Plataforma para orquestar múltiples agentes de IA que colaboran en pipelines de razonamiento complejos. El sistema permite definir flujos de trabajo donde agentes especializados ejecutan tareas específicas: planificación, desarrollo, diseño, testing y documentación. Cada agente opera con su propio contexto, memoria y herramientas, coordinados por un orchestrator central que gestiona el ciclo de vida de las sesiones y la comunicación entre agentes.

## Arquitectura: Orchestrator → Sub-Agentes → Tools

```
┌────────────────────────────────────────────────────────┐
│                    API Layer (FastAPI)                 │
├────────────────────────────────────────────────────────┤
│                    Orchestrator                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Planner │ │   Dev   │ │Designer │ │ Tester  │       │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘       │
│       │           │           │           │            │
│       └───────────┴───────────┴───────────┘            │
│                        │                               │
│                  Tool Registry                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │  RAG    │ │   LLM   │ │  Code   │ │  File   │       │
│  │ Tools   │ │  Caller │ │  Exec   │ │  System │       │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘       │
├────────────────────────────────────────────────────────┤
│              Infrastructure Layer (Docker)             │
│  Vector DB │ Message Queue │ Cache │ Object Storage    │
└────────────────────────────────────────────────────────┘
```

El orchestrator recibe una tarea, la descompone en sub-tareas, las asigna a los agentes apropiados, coordina la ejecución y consolida los resultados. Los agentes acceden a herramientas compartidas a través del Tool Registry, que gestiona permisos, rate limiting y logging.

## Flujo de Razonamiento: Plan → Execute → Observe → Reflect

1. **Plan**: El agente planificador analiza la solicitud, descompone en pasos, identifica dependencias y genera un plan de ejecución.
2. **Execute**: Los agentes ejecutan los pasos del plan utilizando sus herramientas asignadas.
3. **Observe**: Cada agente recolecta resultados, métricas y feedback de la ejecución.
4. **Reflect**: Los agentes analizan los resultados, identifican desviaciones del plan original y proponen ajustes.

Este ciclo se repite hasta que la tarea se completa o se alcanza un máximo de iteraciones (default: 5).

## Modelo de Datos

### Sesiones
- `session_id`: UUID v4
- `status`: pending | planning | executing | observing | reflecting | completed | failed
- `task`: descripción de la tarea principal
- `plan`: plan de ejecución estructurado
- `created_at`, `updated_at`, `completed_at`

### Mensajes
- `message_id`: UUID v4
- `session_id`: UUID v4 → FK a sesiones
- `agent_id`: string → origen del mensaje
- `role`: system | user | assistant | tool
- `content`: string (contenido del mensaje)
- `metadata`: dict (tokens, modelo, latency)
- `parent_id`: UUID v4 | null (para hilos de conversación)

### Memoria
- `memory_id`: UUID v4
- `session_id`: UUID v4 → FK a sesiones
- `agent_id`: string
- `type`: short_term | long_term | episodic
- `content`: string | vector(embedding)
- `timestamp`: datetime
- `ttl`: int (segundos, solo para short_term)

### Tools
- `tool_id`: string (nombre único)
- `description`: string
- `parameters`: JSON Schema (Pydantic)
- `required_permissions`: list[string]
- `rate_limit`: int (llamadas por minuto)
- `timeout`: int (segundos)

## Estrategia RAG

### Chunking
- Los documentos se dividen en chunks de 512-1024 tokens con overlap de 128 tokens.
- Para código fuente: chunking por función/clase con contexto del archivo.
- Para documentación: chunking semántico por secciones (headers).

### Embedding
- Modelo primario: `text-embedding-3-small` (dimensionalidad 1536, eficiente).
- Modelo secundario: `intfloat/e5-mistral-7b-instruct` (para consultas complejas).
- Estrategia: multi-vector por chunk (resumen + fragmentos clave).

### Retrieval
- Hybrid search: BM25 (50%) + vector search (50%) con peso ajustable dinámicamente.
- Top-K: 10 resultados iniciales, rerank a 5 finales.
- Filtros adicionales: por tipo de documento, fecha, agente destino.

### Reranking
- Cross-encoder `CohereRerank` con threshold de relevancia > 0.5.
- Reordenamiento y filtrado de resultados según score.

## Manejo de Errores y Fallbacks en Cadenas de LLM

- Cada paso de la cadena debe tener un handler `try/except` que capture:
  - `RateLimitError`: esperar y reintentar con backoff.
  - `TimeoutError`: reducir temperatura y reintentar con prompt simplificado.
  - `ValidationError`: extraer error de validación y pedir corrección al LLM.
  - `ContextLengthExceeded`: aplicar compresión contextual y reintentar.
- Fallback global: si tras 3 reintentos el paso falla, registrar el error detallado y continuar con el siguiente paso (graceful degradation).
- Dead letter queue: los pasos que fallan definitivamente se almacenan para revisión manual.

## Seguridad: Guardrails, Validación de Inputs/Outputs

- **Input Guardrails**: Validar todas las entradas contra inyección de prompts (prompt injection detection). Usar `NeMo Guardrails` o `Guardrails AI`.
- **Output Guardrails**: Verificar que los outputs no contengan:
  - Código malicioso o comandos peligrosos.
  - Información sensible (PII, credenciales).
  - Alucinaciones factuales (verificación con retrieval de grounding).
- **Rate Limiting por Usuario**: 100 req/min por usuario, 1000 req/hora.
- **Autenticación y Autorización**: API Keys con JWT, permisos por rol (admin, developer, viewer).
- **Audit Log**: Todos los accesos y operaciones se registran con timestamp, usuario, acción y resultado.
