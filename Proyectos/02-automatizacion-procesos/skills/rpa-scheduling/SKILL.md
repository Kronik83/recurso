---
name: rpa-scheduling
description: Programación de tareas automatizadas con cron, triggers por eventos, webhooks, calenderización y gestión de dependencias temporales.
---

# Skill: Programación y Scheduling RPA

## Descripción

Este skill cubre la programación y disparo de pipelines de automatización, incluyendo expresiones cron, triggers basados en eventos, webhooks, calendarios laborales, gestión de dependencias temporales y políticas de ejecución.

## Temas Cubiertos

### 1. Tipos de Trigger

| Tipo | Descripción | Latencia | Caso de Uso |
|---|---|---|---|
| **Cron** | Programado con expresión cron | Fija | Procesos batch nocturnos, backups |
| **Interval** | Cada N segundos/minutos/horas | Fija | Monitoreo periódico |
| **Evento (Kafka)** | Mensaje en topic específico | Tiempo real | Procesar pedidos nuevos |
| **Evento (RabbitMQ)** | Mensaje en exchange/queue | Tiempo real | Sincronización entre sistemas |
| **Webhook** | Llamada HTTP entrante | Tiempo real | Integración con SaaS |
| **File Watch** | Nuevo archivo en directorio | ~1s | Procesar archivos SFTP |
| **API (Manual)** | Llamada a API de orquestación | Inmediato | Ejecución bajo demanda |
| **Chain** | Completación de otro pipeline | Inmediato | Pipeline de dependencia |
| **Calendar** | Día específico (ej: último día hábil del mes) | Fija | Cierres contables |

### 2. Expresiones Cron

Formato estándar: `minuto hora día-del-mes mes día-de-la-semana`

Ejemplos comunes:
```
# Cada hora
0 * * * *

# Cada día a las 3 AM
0 3 * * *

# Cada lunes a las 6 AM
0 6 * * 1

# Primer día de cada mes a las 2 AM
0 2 1 * *

# Cada 15 minutos
*/15 * * * *

# Días hábiles a las 8 AM y 6 PM
0 8,18 * * 1-5

# Último día del mes a las 23:30
30 23 * * *  # requiere calenderización especial

# Cada 2 horas entre 8 AM y 6 PM
0 8-18/2 * * *
```

### 3. Calendarios y Días Laborales

Definición de calendario:
```yaml
calendar:
  name: "mexico_habil"
  timezone: "America/Mexico_City"
  working_days:
    - monday
    - tuesday
    - wednesday
    - thursday
    - friday
  holidays:
    - date: "2026-01-01"
      name: "Año Nuevo"
    - date: "2026-02-02"
      name: "Día de la Constitución"
    # ... más días festivos
  business_hours:
    start: "08:00"
    end: "18:00"
    exclude_outside: true
  special_rules:
    - condition: "last_business_day_of_month"
      action: "force_run_at 23:00"
    - condition: "day_before_holiday"
      action: "run_at 12:00"
```

### 4. Políticas de Ejecución

```yaml
schedule:
  cron: "0 */6 * * *"
  policies:
    # Evitar ejecución concurrente del mismo pipeline
    concurrency: forbid
    # Si se salta una ejecución, alcanzarla cuando se pueda
    catch_up: true
    catch_up_limit: 5  # máximo ejecuciones pendientes a alcanzar
    # Timeout máximo de la ejecución programada
    timeout: 3600
    # Retry si falla la ejecución programada
    retry_on_failure: true
    retry_max: 3
    retry_delay: 300
    # No ejecutar en fines de semana (a menos que sea crítico)
    exclude_days:
      - saturday
      - sunday
    # Ejecutar solo si se cumplen condiciones
    conditions:
      - type: "dependency"
        pipeline: "backup_noche_anterior"
        status: "completed"
        max_age_hours: 24
      - type: "resource"
        min_workers_available: 3
```

### 5. Políticas de Concurrencia

| Política | Comportamiento | Uso |
|---|---|---|
| `allow` | Permitir ejecuciones simultáneas | Pipelines de solo lectura |
| `forbid` | Rechazar si ya hay una ejecución activa | Pipelines que modifican datos |
| `queue` | Encolar ejecuciones si hay una activa | Pipelines con rate limit |
| `replace` | Cancelar ejecución anterior y empezar nueva | Pipelines de estado |
| `skip` | Omitir si ya hay una ejecución activa | Pipelines programados frecuentes |

### 6. Triggers por Evento (Kafka/RabbitMQ)

Configuración de trigger por evento:
```yaml
event_trigger:
  type: kafka
  config:
    bootstrap_servers: "kafka:9092"
    topic: "pedidos_nuevos"
    group_id: "rpa-pedidos-processor"
    schema_registry: "http://schema-registry:8081"
    value_schema: "PedidoEvent"
    key_deserializer: "string"
    value_deserializer: "avro"
    auto_offset_reset: "earliest"
    concurrency: 10
    batch_size: 100
    max_poll_interval_ms: 300000
  pipeline_mapping:
    event_type_field: "tipo_pedido"
    mapping:
      "nacional": "procesar_pedido_nacional"
      "internacional": "procesar_pedido_internacional"
      "urgente": "procesar_pedido_urgente"
    default_pipeline: "procesar_pedido_generico"
```

### 7. Webhooks

Configuración de webhook entrante:
```yaml
webhook_trigger:
  path: "/webhooks/sap/orders"
  method: POST
  secret: "whsec_..."  # almacenado en Vault
  signature_header: "X-SAP-Signature"
  signature_algorithm: "hmac-sha256"
  rate_limit:
    requests_per_second: 10
    burst: 20
  validation:
    require_fields:
      - "order_id"
      - "customer_id"
      - "items"
    schema:
      type: object
      properties:
        order_id:
          type: string
          pattern: "^ORD\\d{10}$"
  response:
    success_status: 202
    success_body:
      message: "Pipeline iniciado"
      execution_id: "{{ execution_id }}"
```

### 8. Dependencias entre Pipelines

```yaml
pipeline_dependency:
  pipeline: "generar_reporte_mensual"
  dependencies:
    - pipeline: "sincronizar_ventas"
      required_status: "completed"
      max_age: "24h"
    - pipeline: "sincronizar_compras"
      required_status: "completed"
      max_age: "24h"
    - pipeline: "calcular_inventario"
      required_status: "completed"
      max_age: "1h"
  execution:
    when_all_ready: true
    max_wait_time: "2h"
    on_timeout: "skip"
```

### 9. Monitoreo de Scheduling

- **Próximas ejecuciones**: vista de calendario con pipelines programados
- **Ejecuciones saltadas**: alerta si un pipeline no se ejecutó en su ventana esperada
- **Atraso acumulado**: medir diferencia entre hora programada y hora real de ejecución
- **Cobertura de scheduling**: porcentaje de ejecuciones programadas que se completaron exitosamente
- **Tasa de omitidos**: pipelines que se saltaron por política de concurrencia
