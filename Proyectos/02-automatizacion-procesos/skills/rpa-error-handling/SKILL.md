---
name: rpa-error-handling
description: Estrategias de reintento, circuit breaker, dead letter queues, compensación de transacciones y manejo de fallos en automatizaciones RPA.
---

# Skill: Manejo de Errores en RPA

## Descripción

Este skill cubre las estrategias y patrones para el manejo robusto de errores en la plataforma RPA/BPM, incluyendo reintentos inteligentes, circuit breaker, dead letter queues, compensación de transacciones y recuperación ante fallos.

## Temas Cubiertos

### 1. Clasificación de Errores

```
ERROR
├── TRANSIENTE (reintentar automáticamente)
│   ├── Timeout de conexión
│   ├── HTTP 429 (Rate Limit)
│   ├── HTTP 5xx (Error servidor)
│   ├── Conexión rechazada
│   ├── Deadlock BD (PostgreSQL 40P01)
│   └── Kafka/RabbitMQ temporalmente no disponible
│
├── PERMANENTE (enviar a DLQ sin reintento)
│   ├── HTTP 4xx (400, 401, 403, 404, 409, 422)
│   ├── Error de validación de datos
│   ├── Esquema inválido
│   ├── Recurso no encontrado
│   └── Permiso denegado
│
└── FATAL (detener pipeline inmediatamente)
    ├── Error de infraestructura (disco lleno, sin memoria)
    ├── Error de seguridad (credenciales rotas)
    ├── Error de configuración
    └── Error en el framework/core del pipeline
```

### 2. Estrategias de Reintento

**Backoff Exponencial:**
```python
def calculate_delay(attempt: int, base_interval: float, max_interval: float) -> float:
    delay = base_interval * (2 ** (attempt - 1))
    jitter = random.uniform(0, delay * 0.1)  # 10% jitter
    return min(delay + jitter, max_interval)
```

| Estrategia | Patrón | Uso |
|---|---|---|
| Linear | `delay = base_interval * attempt` | APIs con rate limit conocido |
| Exponential | `delay = base * 2^attempt` | Errores de servidor, timeouts |
| Exponential + Jitter | `delay + random(0, delay*0.1)` | Evitar thundering herd |
| Immediate | `delay = 0` | Deadlocks, conflictos de concurrencia |
| Custom | Configurable por tarea | Casos específicos |

### 3. Dead Letter Queue (DLQ)

Estructura del mensaje en DLQ:
```json
{
  "dlq_id": "uuid-dlq-001",
  "original_execution_id": "uuid-exec-123",
  "task_id": "cargar_erp",
  "pipeline_name": "sincronizar_clientes",
  "failed_at": "2026-06-25T10:30:00Z",
  "attempts": 3,
  "error": {
    "type": "PERMANENT",
    "code": "HTTP_422",
    "message": "Unprocessable Entity: campo 'rfc' inválido",
    "details": {
      "status_code": 422,
      "response_body": "{\"error\": \"rfc_invalido\", \"campos\": [\"rfc\"]}",
      "request_payload": {"nombre": "...", "rfc": "...", ...}
    }
  },
  "input_data": {
    "full_sync": false,
    "date_from": "2026-06-24T10:00:00Z"
  },
  "context": {
    "task_sequence": ["validar_parametros", "extraer_clientes_crm", "transformar_datos"],
    "partial_results": {
      "clientes_extraidos": 150,
      "clientes_transformados": 149
    }
  },
  "review_status": "pending",
  "reviewed_by": null,
  "reviewed_at": null,
  "resolution": null
}
```

### 4. Políticas de DLQ

- **Cola primaria**: reintentos automáticos con backoff
- **Cola secundaria (DLQ)**: después de agotar reintentos, mover a DLQ
- **Notificación**: alerta cuando un mensaje llega a DLQ
- **Revisión periódica**: dashboard para revisar y resolver mensajes en DLQ
- **Opciones de resolución**: reenviar, descartar, modificar y reenviar, ignorar
- **TTL**: mensajes en DLQ expiran después de 30 días si no se revisan

### 5. Compensación y Rollback

Cada tarea que modifica estado debe tener una tarea de compensación asociada:

```yaml
tasks:
  - id: crear_cliente_erp
    type: connector
    connector: rest
    config:
      url: "https://erp/api/v1/clientes"
      method: POST
    compensation:
      task_id: eliminar_cliente_erp
      config:
        url: "https://erp/api/v1/clientes/{id}"
        method: DELETE

  - id: eliminar_cliente_erp
    type: connector
    connector: rest
    config:
      url: "https://erp/api/v1/clientes/{id}"
      method: DELETE
```

- Las compensaciones se ejecutan en orden inverso al DAG
- Si una compensación falla, se intenta N veces antes de escalar a operaciones
- Las compensaciones son idempotentes (ejecutar DELETE dos veces no debe fallar)
- Registrar todas las compensaciones ejecutadas para auditoría

### 6. Graceful Degradation

- Si una integración está caída, el pipeline puede continuar con datos en caché
- Las tareas no críticas pueden omitirse (skip) si fallan
- Modo degraded: ejecutar pipeline con funcionalidad reducida
- Política de partial success: algunas tareas fallan pero el pipeline completa parcialmente
- Los resultados parciales se registran para revisión manual

### 7. Health Checks y Self-Healing

- Health check periódico de todos los conectores (cada 60s)
- Si un conector falla el health check, se abre el circuit breaker automáticamente
- Auto-recovery: intentar reconectar cada período configurable
- Si el worker falla, otro worker toma las tareas pendientes (redistribución)
- Las ejecuciones en workers caídos se reintentan automáticamente en otros workers
