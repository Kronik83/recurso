# AGENTS.md - Reglas y Convenciones del Proyecto

## Diseño de Agentes con Roles Específicos

- Cada agente debe tener un rol único y bien definido con responsabilidades no solapadas.
- Los agentes se comunican mediante mensajes estructurados siguiendo el protocolo interno del orchestrator.
- Cada agente expone un conjunto limitado de herramientas (tools) que define explícitamente en su configuración.
- El modo de operación (mode) debe especificar si el agente es `full` (autónomo), `plan` (solo planea) o `execute` (solo ejecuta).
- La temperatura del agente debe ajustarse según la tarea: 0.0-0.2 para tareas determinísticas, 0.3-0.7 para creativas.

## Patrones RAG (Retrieval Augmented Generation)

- Usar chunking semántico con superposición (overlap) de 10-15% entre chunks.
- Los embeddings deben generarse con modelos específicos para el dominio (ej. `text-embedding-3-small` para código, `e5-mistral-7b-instruct` para documentación).
- Implementar hybrid search: BM25 + búsqueda vectorial con weighting dinámico según la consulta.
- El reranking debe aplicarse con modelos cross-encoder (ej. `CohereRerank`, `BGERerank`) sobre los top-K resultados del retrieval inicial.
- Cachear embeddings y resultados de retrieval en memoria (Redis/valkey) con TTL configurable.

## Manejo de Contexto y Memoria (Corto/Largo Plazo)

- Memoria a corto plazo: ventana deslizante de los últimos N mensajes (configurable por agente, default N=20).
- Memoria a largo plazo: almacenamiento vectorial de episodios completos con resúmenes periódicos (summarization cada K iteraciones).
- Implementar mecanismo de forgetting: cuando el contexto excede el límite de tokens, resumir mensajes antiguos preservando decisiones clave.
- Usar técnicas de compresión contextual: `LLMLingua` o `Selective-Context` para reducir el tamaño del prompt sin perder información crítica.

## Llamadas Async a LLMs con Rate Limiting y Reintentos

- Todas las llamadas a LLMs deben ser asíncronas usando `asyncio` con `httpx.AsyncClient` o `aiohttp`.
- Implementar rate limiting con token bucket algorithm por modelo y por API key.
- Estrategia de reintentos: exponential backoff con jitter (espera base: 1s, max: 60s, factor: 2, jitter: 0.1).
- Timeout configurable por llamada: default 30s para completion, 60s para streaming.
- Circuit breaker: después de 5 fallos consecutivos en 1 minuto, abrir circuito por 30 segundos.

## Validación de Outputs de LLMs (Structured Output, Pydantic)

- Todos los outputs estructurados deben definirse como modelos Pydantic v2 con validación estricta.
- Usar `with_structured_output()` de LangChain o `response_model` de LlamaIndex para forzar el esquema.
- Validación secundaria: después del parseo inicial, ejecutar validadores personalizados (range checks, regex, referential integrity).
- Fallback: si el output no valida, reintentar con el mensaje de error como feedback (self-correcting loop, máximo 3 intentos).
- Registrar todos los fallos de validación como eventos de observabilidad.

## Logging y Observabilidad de Trazas de Razonamiento

- Cada paso del flujo de razonamiento (plan → execute → observe → reflect) debe generar un evento trazable.
- Usar OpenTelemetry para instrumentar todas las llamadas a LLMs, retrievals y tool executions.
- Los spans deben incluir: agent_id, session_id, step_type, input_tokens, output_tokens, latency_ms, model_name.
- Implementar logging estructurado en JSON con `structlog` o `loguru` con niveles: DEBUG (traza completa), INFO (pasos), WARNING (reintentos), ERROR (fallos).
- Dashboard: los logs deben alimentar Grafana/Loki para visualización en tiempo real.

## Testing con Mocking de LLMs

- Usar `pytest` con `pytest-asyncio` para pruebas asíncronas.
- Mockear LLMs con `LangChainMock` o `responses` interceptando peticiones HTTP a las APIs.
- Probar todos los flujos de error: timeouts, rate limits, bad requests, tokens agotados.
- Las pruebas de RAG deben usar bases vectoriales en memoria (FAISS, Chroma in-memory).
- Cobertura mínima: 90% en lógica de agentes, 80% en integración con tools.
