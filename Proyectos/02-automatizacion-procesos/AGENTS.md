---
description: Sistema de Automatización de Procesos RPA/BPM - Reglas y convenciones del proyecto
mode: auto
temperature: 0.3
steps:
  - Leer y comprender la arquitectura de pipelines del sistema
  - Identificar el proceso y las tareas involucradas antes de modificar
  - Validar que los cambios cumplan con las reglas de idempotencia y reintentos
  - Verificar la trazabilidad y logging de las ejecuciones
  - Ejecutar pruebas unitarias y de integración de pipelines
permission: full
---

# Reglas del Proyecto RPA/BPM

## Diseño de Pipelines de Automatización

Cada proceso de automatización se modela como un DAG (Directed Acyclic Graph) de tareas interdependientes:

```
pipelines/
├── facturacion/
│   ├── pipeline_emitir_facturas.yaml
│   └── pipeline_validar_cfdi.yaml
├── nominas/
│   ├── pipeline_calculo_nomina.yaml
│   └── pipeline_pago_nomina.yaml
└── integraciones/
    ├── pipeline_sincronizar_erp.yaml
    └── pipeline_respaldar_datos.yaml
```

- Cada pipeline se define en un archivo YAML/JSON con su DAG de tareas
- Las tareas dentro de un pipeline se ejecutan según sus dependencias (paralelizable cuando no hay dependencias)
- Un pipeline debe ser atómico: o se completa exitosamente o se revierte (rollback) completamente
- Los pipelines NO deben tener dependencias circulares

## Manejo de Errores y Reintentos

- Toda tarea debe definir su estrategia de reintento: máximo de intentos, intervalo entre intentos, backoff (lineal/exponencial)
- Después de agotar los reintentos, la tarea pasa a estado `fallido` y se ejecuta la política de compensación
- Las tareas fallidas se enrutan a una Dead Letter Queue (DLQ) para revisión manual
- Los errores transitorios (timeout, conexión, rate limiting) se reintentan automáticamente
- Los errores permanentes (validación, datos inválidos, esquema incorrecto) se marcan sin reintento

## Idempotencia en Tareas Repetitivas

- Cada tarea debe ser idempotente: ejecutarla N veces debe producir el mismo resultado que ejecutarla una vez
- Usar idempotency key en cada ejecución: `{pipeline_id}-{task_id}-{execution_id}`
- Las operaciones de escritura deben verificar si el registro ya fue procesado antes de insertar/actualizar
- Los side effects (envío de emails, llamadas API externas) deben protegerse con check de idempotencia
- Implementar tabla de `processed_transactions` para tracking de operaciones completadas

## Logging y Trazabilidad de Ejecuciones

- Cada ejecución de pipeline genera un `execution_id` UUID único que se propaga a todas las tareas
- Loggear en cada paso: inicio de ejecución, tareas completadas, errores, reintentos, finalización
- Estructura de log: `[timestamp] [execution_id] [task_id] [nivel] mensaje`
- Los logs se almacenan en: consola (stdout) + archivo rotatorio + Elasticsearch/Kibana para búsqueda
- Niveles de log: TRACE (pasos internos), DEBUG (variables), INFO (hitos), WARN (reintentos), ERROR (fallos)
- Trazabilidad extremo a extremo: desde el trigger inicial hasta la finalización del pipeline

## Concurrencia y Paralelismo

- Los pipelines pueden ejecutar tareas independientes en paralelo (múltiples workers/hilos)
- Configuración de concurrencia: máximo N tareas simultáneas por pipeline, máximo M ejecuciones simultáneas por worker
- Uso de semáforos y locks para acceso a recursos compartidos (archivos, APIs con rate limit)
- Pool de workers configurables: número de workers, memoria por worker, timeout por tarea
- Evitar starvation: las tareas largas no deben bloquear indefinidamente a las tareas cortas

## Integración con APIs Externas

- Toda integración externa debe implementar circuit breaker para evitar fallos en cascada
- Timeout configurable por integración (conexión: 10s, lectura: 60s)
- Las credenciales de integración se gestionan en un vault de secretos (HashiCorp Vault / AWS Secrets Manager)
- Rate limiting: respetar los límites de la API externa con cola de espera
- Versionado de integraciones: mantener compatibilidad hacia atrás por al menos 1 versión mayor
- Logging de todas las llamadas externas: request, response, duración, código de estado

## Testing de Pipelines

- Unitario: probar cada tarea de forma aislada con mocks de dependencias externas
- Integración: probar el DAG completo en un entorno de prueba con servicios simulados
- Escenarios de error: probar reintentos, fallos de conexión, timeouts, datos inválidos
- Pruebas de concurrencia: ejecutar N pipelines simultáneos y verificar que no hay condiciones de carrera
- Validación de idempotencia: ejecutar el mismo pipeline dos veces y verificar que no hay duplicados
