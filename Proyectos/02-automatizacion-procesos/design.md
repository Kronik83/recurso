# Diseño Arquitectónico - Sistema de Automatización de Procesos (RPA/BPM)

## Visión del Sistema

Plataforma empresarial para diseñar, ejecutar, monitorear y optimizar flujos de trabajo automatizados. El sistema permite modelar procesos de negocio como DAGs de tareas, integrando sistemas heterogéneos mediante conectores estandarizados y orquestando la ejecución con manejo de errores, reintentos y trazabilidad completa.

### Stack Tecnológico

| Componente | Tecnología | Justificación |
|---|---|---|
| Orquestador | Python (FastAPI + Celery) | Madurez en flujos de trabajo, ecosistema RPA |
| Workers | Node.js + Go | Concurrencia, rendimiento en tareas paralelas |
| Mensajería | RabbitMQ + Kafka | Colas de trabajo, eventos, DLQ |
| Base de Datos | PostgreSQL + MongoDB | Datos estructurados (procesos) + logs (ejecuciones) |
| Monitoreo | Prometheus + Grafana + ELK | Observabilidad completa |
| Contenedores | Docker + Kubernetes | Escalabilidad horizontal, aislamiento |
| Almacenamiento | MinIO (S3-compatible) | Artefactos, logs, resultados de ejecuciones |

## Arquitectura de Pipelines (DAG de Tareas)

Los procesos de automatización se modelan como grafos acíclicos dirigidos (DAG) donde cada nodo es una tarea y las aristas representan dependencias de ejecución.

```
                    ┌─────────────────────────────────────────────┐
                    │                PIPELINE                     │
                    │  ┌───────┐                                  │
                    │  │ INICIO│                                  │
                    │  └───┬───┘                                  │
                    │      │                                      │
                    │  ┌───▼────────┐                             │
                    │  │ Tarea 1    │ (Validar datos entrada)     │
                    │  │ Normalizar │                             │
                    │  └───┬────────┘                             │
                    │      │                                      │
                    │  ┌───▼────────┐    ┌───────────────────┐    │
                    │  │ Tarea 2    │    │   Tarea 3         │    │
                    │  │ Transformar│◄──►│ Enriquecer datos  │    │
                    │  └───┬────────┘    └────────┬──────────┘    │
                    │      │                      │               │
                    │  ┌───▼──────────────────────▼──────────┐    │
                    │  │           Tarea 4                   │    │
                    │  │     Cargar en sistema destino       │    │
                    │  └───┬─────────────────────────────────┘    │
                    │      │                                      │
                    │  ┌───▼────────┐                             │
                    │  │ Tarea 5    │ (Limpiar temporales, log)   │
                    │  │ Finalizar  │                             │
                    │  └────────────┘                             │
                    └─────────────────────────────────────────────┘
```

### Componentes del Pipeline

1. **Trigger**: Inicia la ejecución del pipeline (programado, evento, webhook, manual)
2. **Tareas**: Unidades atómicas de trabajo con entrada/salida definidas
3. **Transiciones**: Aristas que conectan tareas con condiciones (si éxito → siguiente, si fallo → reintento/DLQ)
4. **Contexto de Ejecución**: Objeto compartido que fluye a través del pipeline con datos intermedios
5. **Handlers**: Manejadores de error, timeout, compensación por tarea

## Modelo de Datos

### Entidades Principales

**Procesos y Pipelines:**
- `rpa_pipeline`: id, nombre, version, descripcion, definicion_dag (JSONB), estado (activo/inactivo/borrador), creado_por, fecha_creacion
- `rpa_pipeline_version`: id, pipeline_id, version, definicion_dag (JSONB), changelog, publicado_por, fecha_publicacion
- `rpa_tarea_definicion`: id, pipeline_id, nombre, tipo (script/api/transform/notification), configuracion (JSONB), timeout_segundos, max_reintentos, intervalo_reintento, backoff_factor, idempotente

**Ejecuciones:**
- `rpa_ejecucion`: id, pipeline_id, pipeline_version, execution_id (UUID), trigger_tipo (cron/evento/webhook/manual), trigger_config (JSONB), estado (pendiente/ejecutando/completado/fallido/cancelado), fecha_inicio, fecha_fin, duracion_ms, usuario_inicio (si manual)
- `rpa_ejecucion_tarea`: id, ejecucion_id, tarea_definicion_id, execution_id, estado, intento_actual, max_intentos, fecha_inicio, fecha_fin, duracion_ms, resultado (JSONB), error (JSONB), idempotency_key
- `rpa_ejecucion_log`: id, ejecucion_id, tarea_ejecucion_id, timestamp, nivel, mensaje, datos (JSONB opcional)

**Estado y Control:**
- `rpa_estado_proceso`: id, tipo_proceso, clave_externa, estado_actual, datos_contexto (JSONB), version, ultima_ejecucion_id, fecha_actualizacion
- `rpa_idempotencia`: idempotency_key, execution_id, tarea_definicion_id, resultado, fecha_ejecucion, expira_en (TTL index)
- `rpa_dead_letter_queue`: id, execution_id, tarea_definicion_id, error (JSONB), datos_entrada (JSONB), fecha_fallo, fecha_revision, estado_revision (pendiente/en_analisis/resuelto/descartado)

**Programación:**
- `rpa_cron_programacion`: id, pipeline_id, expresion_cron, zona_horaria, activa, parametros (JSONB), ultima_ejecucion, proxima_ejecucion, creado_por
- `rpa_evento_trigger`: id, pipeline_id, tipo_evento (mensaje_rabbitmq/topic_kafka/webhook), configuracion (JSONB), activo

## Manejo de Estados

### Ciclo de Vida de una Ejecución de Pipeline

```
                    ┌──────────┐
                    │ PENDIENTE│
                    └────┬─────┘
                         │
                    ┌────▼─────┐
              ┌─────│EJECUTANDO│─────┐
              │     └────┬─────┘     │
         (todas tareas   │          (error no
          completadas)   │         recuperable)
              │     ┌────▼─────┐     │
              ├────►│COMPLETADO│     │
              │     └──────────┘     │
              │                      │
              │     ┌──────────┐     │
              └────►│ FALLIDO  │◄────┘
                    └────┬─────┘
                         │
                    ┌────▼─────┐
                    │ CANCELADO│
                    └──────────┘
```

### Ciclo de Vida de una Tarea Individual

```
                    ┌──────────┐
                    │ PENDIENTE│
                    └────┬─────┘
                         │
                    ┌────▼─────┐
               ┌───►│EJECUTANDO│
               │    └────┬─────┘
               │         │
          (reintentar) ┌─┴───────────┐
               │       │             │
               │  ┌────▼─────┐  ┌───▼──────────┐
               │  │COMPLETADO│  │ ERROR        │
               │  └──────────┘  │ (transitorio)│
               │                └───┬──────────┘
               │                    │
               │              (reintentos
               │               agotados?)
               │                    │
               │           ┌────────┴────────┐
               │           │                 │
               │     ┌─────▼──────┐   ┌──────▼──────┐
               │     │ FALLIDO    │   │ REINTENTANDO│──► (vuelve a
               │     │ (a DLQ)    │   │ (intento N) │      ejecutando)
               │     └────────────┘   └─────────────┘
               │
               └─────────────────────────────────────────
```

### Políticas de Transición

- **Completado → Siguiente tarea**: todas las dependencias resueltas exitosamente
- **Completado → Fin**: no hay más tareas dependientes
- **Error transitorio → Reintentando**: si intento_actual < max_intentos
- **Error transitorio → Fallido**: si intento_actual >= max_intentos
- **Error permanente → Fallido**: sin reintento, enviar a DLQ
- **Fallido → Compensación**: ejecutar tareas de rollback del pipeline
- **Cancelado**: interrupción manual o por timeout global del pipeline

## Estrategia de Integración con Sistemas Externos

### Conectores Estandarizados

| Tipo | Protocolo | Librería | Configuración |
|---|---|---|---|
| REST | HTTP/HTTPS | aiohttp / requests | URL, método, headers, auth, timeout |
| SOAP | XML/SOAP | zeep / suds | WSDL, operación, parámetros |
| gRPC | HTTP/2 | grpcio | proto, servicio, método |
| Base de datos | SQL | SQLAlchemy / psycopg2 | connection string, query |
| Archivos | SFTP/FTP | paramiko / pysftp | host, puerto, credenciales |
| Cola | AMQP/STOMP | pika / aio-pika | exchange, routing_key |
| Email | SMTP/IMAP | smtplib / imaplib | servidor, puerto, TLS |

### Patrones de Integración

- **Polling**: consultar periódicamente cambios en el sistema origen (para sistemas sin webhooks)
- **Webhook**: recibir notificaciones push de cambios (sistemas modernos)
- **Change Data Capture (CDC)**: leer el log de transacciones de la BD origen (Debezium + Kafka)
- **Batch**: procesamiento programado de lotes de datos (archivos CSV, JSON, XML)
- **Streaming**: procesamiento continuo de eventos en tiempo real (Kafka Streams)

### Circuit Breaker

- Estado: CERRADO → ABIERTO (tras N fallos en ventana de tiempo) → SEMI-ABIERTO (tras tiempo de espera)
- Configuración por integración: umbral de fallos, ventana de tiempo, tiempo de espera de recuperación
- Fallback: respuesta en caché, cola de reintentos, notificación de degradación

## Monitoreo y Alertas

### Métricas Clave (Prometheus)

- `rpa_pipelines_ejecutados_total`: contador de ejecuciones por pipeline y estado
- `rpa_tareas_duracion_segundos`: histograma de duración de tareas
- `rpa_pipelines_en_ejecucion`: gauge de ejecuciones activas
- `rpa_dead_letter_queue_size`: gauge de mensajes en DLQ
- `rpa_errores_total`: contador de errores por tipo y tarea
- `rpa_reintentos_total`: contador de reintentos ejecutados
- `rpa_integracion_duracion_segundos`: histograma de llamadas externas
- `rpa_circuit_breaker_estado`: gauge del estado de cada circuit breaker

### Alertas (Alertmanager)

- **CRÍTICA**: Pipeline en estado fallido más de 30 minutos sin revisión
- **CRÍTICA**: DLQ con más de 100 mensajes sin procesar
- **WARN**: Tasa de error > 10% en las últimas 100 ejecuciones
- **WARN**: Duración de pipeline excede el percentil 99 histórico
- **INFO**: Circuit breaker abierto para integración externa
- **INFO**: Worker con uso de memoria > 80%

### Dashboard (Grafana)

- Vista general: pipelines activos, ejecuciones por hora, tasa de éxito/fallo
- Vista de pipeline: DAG en tiempo real con colores por estado, duración por tarea
- Vista de integraciones: estado de circuit breakers, latencia, tasa de error
- Vista de workers: uso de CPU/memoria, tareas procesadas, cola de espera
- Vista de logs: búsqueda en Elasticsearch con filtros por execution_id, nivel, tarea
