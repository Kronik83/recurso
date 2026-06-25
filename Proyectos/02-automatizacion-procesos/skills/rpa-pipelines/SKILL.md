---
name: rpa-pipelines
description: Diseño de DAGs de automatización, definición de tareas, manejo de estados, contexto de ejecución y transiciones entre tareas en pipelines RPA.
---

# Skill: Diseño de Pipelines RPA

## Descripción

Este skill cubre el diseño e implementación de pipelines de automatización utilizando DAGs (Directed Acyclic Graphs), incluyendo definición de tareas, manejo de estados, transiciones, contexto de ejecución y estrategias de paralelización.

## Temas Cubiertos

### 1. Definición de Pipeline (YAML)

```yaml
pipeline:
  name: sincronizar_clientes_erp
  version: "1.0"
  description: Sincroniza clientes desde CRM externo al ERP cada hora
  idempotent: true
  max_execution_time: 300  # segundos
  tags:
    - integracion
    - clientes
    - crm

  input_schema:
    type: object
    properties:
      full_sync:
        type: boolean
        default: false
      date_from:
        type: string
        format: date

  tasks:
    - id: validar_parametros
      type: script
      script: tasks/validar_parametros.py
      retry: 0
      timeout: 10
      on_success: extraer_clientes_crm
      on_failure: fail

    - id: extraer_clientes_crm
      type: connector
      connector: rest
      config:
        url: "https://crm.example.com/api/v1/clientes"
        method: GET
        auth: oauth2
      retry:
        max: 3
        interval: 5
        backoff: exponential
      timeout: 60
      on_success: transformar_datos
      on_failure: fail

    - id: transformar_datos
      type: script
      script: tasks/transformar_clientes.py
      retry: 0
      timeout: 120
      on_success: cargar_erp
      on_failure: fail

    - id: cargar_erp
      type: connector
      connector: rest
      config:
        url: "https://erp.example.com/api/v1/clientes/bulk"
        method: POST
        auth: api_key
      retry:
        max: 2
        interval: 10
        backoff: linear
      timeout: 180
      on_success: notificar_exito
      on_failure: compensar_carga

    - id: compensar_carga
      type: script
      script: tasks/compensar_carga.py
      retry: 0
      timeout: 60
      on_success: notificar_fallo
      on_failure: fail

    - id: notificar_exito
      type: notification
      channel: email
      config:
        to: "operaciones@empresa.com"
        subject: "Sincronización completada exitosamente"
        template: templates/sync_success.html
      on_success: complete

    - id: notificar_fallo
      type: notification
      channel: slack
      config:
        webhook_url: "https://hooks.slack.com/services/..."
        message_template: "Pipeline {name} falló en tarea {task_id}: {error}"
      on_success: fail

  output_schema:
    type: object
    properties:
      clientes_procesados:
        type: integer
      clientes_errores:
        type: integer
      duracion_total:
        type: number
```

### 2. Tipos de Tarea

| Tipo | Descripción | Ejemplo |
|---|---|---|
| `script` | Ejecuta un script Python/Node.js | `tasks/procesar_datos.py` |
| `connector` | Llama a un conector registrado | `rest`, `soap`, `grpc`, `sql` |
| `notification` | Envía notificación | `email`, `slack`, `teams`, `webhook` |
| `decision` | Rama condicional basada en datos | `if stock > 0`, `if status == 'OK'` |
| `sub_pipeline` | Ejecuta otro pipeline como subproceso | `pipeline: validar_datos_cliente` |
| `wait` | Espera un tiempo o condición | `delay: 30`, `wait_for: webhook` |
| `transform` | Transformación ETL de datos | `map`, `filter`, `aggregate` |

### 3. Contexto de Ejecución

Cada ejecución de pipeline mantiene un objeto de contexto compartido que fluye a través de todas las tareas:

```json
{
  "execution_id": "uuid-abc-123",
  "pipeline": "sincronizar_clientes_erp",
  "version": "1.0",
  "started_at": "2026-06-25T10:00:00Z",
  "trigger": {
    "type": "cron",
    "value": "0 * * * *"
  },
  "input": {
    "full_sync": false,
    "date_from": "2026-06-24T10:00:00Z"
  },
  "state": {
    "current_task": "extraer_clientes_crm",
    "status": "running",
    "attempt": 1
  },
  "data": {
    "clientes_crm": [],
    "clientes_transformados": [],
    "resultado_carga": null
  },
  "errors": [],
  "metrics": {
    "tasks_completed": 1,
    "tasks_failed": 0,
    "elapsed_seconds": 12.5
  }
}
```

### 4. Estrategias de Paralelización

- **Fan-out**: Una tarea produce N elementos que se procesan en paralelo (ej: procesar cada archivo en un directorio)
- **Fan-in**: N tareas paralelas convergen en una tarea de sincronización (ej: esperar que todas las extracciones terminen)
- **Map-Reduce**: Dividir datos en chunks, procesar en paralelo, agregar resultados
- **Pipeline con particiones**: Procesar diferentes particiones de datos en paralelo (ej: por región, por tipo de cliente)

### 5. Manejo de Timeouts

- Timeout por tarea: configurable en segundos (default: 300)
- Timeout global del pipeline: evita ejecuciones eternas
- Timeout de inicialización: tiempo máximo para que un worker empiece a ejecutar
- Señales de terminación: enviar SIGTERM, esperar grace period, luego SIGKILL
- Los timeouts se registran como error transitorio (con reintento si está configurado)
