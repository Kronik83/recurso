---
name: llm-integration
description: Llamadas a APIs de LLM, rate limiting, retry, streaming, manejo de tokens y configuración de modelos
---

# Skill: Integración con LLMs

## Visión General

Esta skill cubre todo lo necesario para integrar APIs de LLMs (OpenAI, Anthropic, Google, open-source) en el sistema multi-agente. Incluye patrones de llamada, manejo de rate limits, estrategias de reintento, streaming y gestión de tokens.

## Contenido

### 1. Arquitectura de Cliente LLM

Diseñar un cliente LLM abstracto con implementaciones concretas para cada proveedor:

```python
class LLMClient(ABC):
    @abstractmethod
    async def generate(self, messages: list[ChatMessage], **kwargs) -> LLMResponse: ...
    @abstractmethod
    async def stream(self, messages: list[ChatMessage], **kwargs) -> AsyncIterator[StreamChunk]: ...
    @abstractmethod
    async def generate_structured(self, messages: list[ChatMessage], response_model: type[BaseModel], **kwargs) -> BaseModel: ...
```

### 2. Rate Limiting

Implementar Token Bucket Algorithm para controlar el throughput:

```python
class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float, refill_interval: float = 1.0):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate
        self.refill_interval = refill_interval
        self.last_refill = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self, tokens: int = 1, timeout: float = 30.0) -> bool: ...
```

### 3. Estrategia de Reintento

Implementar exponential backoff con jitter:

```python
async def retry_with_backoff(
    func: Callable,
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
    factor: float = 2.0,
    jitter: float = 0.1,
    retryable_exceptions: tuple = (RateLimitError, TimeoutError),
) -> Any: ...
```

### 4. Streaming y Chunking

Manejar respuestas streaming con procesamiento incremental. Implementar buffering de chunks para reducir latencia percibida y permitir cancelación graceful.

### 5. Manejo de Contexto

Técnicas para gestionar el contexto: sliding window, summarization, compresión con LLMLingua, y truncamiento inteligente preservando información crítica.

### 6. Structured Output

Forzar outputs estructurados usando `response_model` de LangChain o `with_structured_output`. Validación con Pydantic v2 y self-correction loop ante fallos de parsing.

### 7. Circuit Breaker

Proteger contra fallos en cascada. Abrir circuito tras N fallos consecutivos, half-open tras timeout, cerrar al recuperarse.
