---
name: etl-pipelines
description: Patrones ETL/ELT, orquestación con Airflow/Prefect, calidad de datos, pipelines incremental y batch processing
---

# ETL/ELT Pipelines Skill

## Descripción

Esta skill cubre el diseño, implementación y operación de pipelines de datos end-to-end. Incluye estrategias de extracción, transformación y carga, patrones de orquestación, manejo de errores, calidad de datos y monitoreo. Cubre tanto batch como streaming, enfocándose en patrones robustos y escalables.

## Contenido

### 1. ETL vs ELT

| Aspecto | ETL Tradicional | ELT Moderno |
|---------|----------------|-------------|
| Transformación | Antes de cargar | Después de cargar |
| Almacenamiento intermedio | Staging area | Data Lake/ Warehouse |
| Herramientas | Informatica, SSIS | dbt, Spark, SQL |
| Escalabilidad | Limitada por servidor ETL | Escala con el warehouse |
| Flexibilidad | Esquema rígido | Schema-on-read |

En proyectos modernos se prefiere ELT con dbt para transformaciones dentro del warehouse.

### 2. Patrones de Extracción

- **Full Snapshot**: Extraer toda la tabla cada vez. Para dimensiones pequeñas (< 100k rows).
- **Incremental Timestamp**: Filtrar por `updated_at > last_watermark`. Requiere índice en la columna.
- **Incremental ID**: WHERE id > last_max_id. Para tablas append-only.
- **CDC (Change Data Capture)**: Usar Debezium + Kafka para capturar inserts/updates/deletes del binlog.
- **API Paginación**: Iterar sobre páginas con cursor o page number. Respetar rate limits.

### 3. Patrones de Carga

```sql
-- Merge (Upsert) Pattern para cargas incrementales
MERGE INTO target t
USING source s ON t.business_key = s.business_key
WHEN MATCHED AND t.updated_at < s.updated_at THEN
    UPDATE SET t.col1 = s.col1, t.updated_at = s.updated_at
WHEN NOT MATCHED THEN
    INSERT (col1, col2, updated_at) VALUES (s.col1, s.col2, s.updated_at);

-- Append Pattern para hechos transaccionales
INSERT INTO f_hecho SELECT * FROM stg WHERE fecha >= '{{ ds }}';
```

### 4. Orquestación con Airflow

Estructura de DAG recomendada:
```python
with DAG(
    dag_id="pipeline_ventas",
    schedule_interval="0 6 * * *",
    catchup=False,
    max_active_runs=1,
) as dag:
    start = DummyOperator(task_id="start")
    extract = PythonOperator(task_id="extract_ventas", python_callable=extract)
    validate = PythonOperator(task_id="validate_quality", python_callable=validate)
    dbt_run = BashOperator(task_id="dbt_run", bash_command="dbt run --select ventas+")
    dbt_test = BashOperator(task_id="dbt_test", bash_command="dbt test --select ventas+")
    notify = SlackWebhookOperator(task_id="notify_success", ...)
    
    start >> extract >> validate >> dbt_run >> dbt_test >> notify
```

### 5. Calidad de Datos en Pipelines

- **Gatekeeper Pattern**: Validar datos antes de cargar. Si la calidad no pasa umbral, abortar pipeline.
- **Dead Letter Queue (DLQ)**: Registrar registros que fallan validación para revisión posterior.
- **Three-Layer Testing**: Validar en fuente (origen), staging (raw), y consumo (marts).
- **Freshness Checks**: Verificar que los datos llegaron dentro de la ventana esperada.

### 6. Manejo de Errores y Recuperación

- **Retry con Backoff Exponencial**: Para errores transitorios (timeout, rate limit, conexión).
- **Idempotencia**: Reprocesar el mismo período debe dar el mismo resultado exacto.
- **Circuit Breaker**: Si N ejecuciones consecutivas fallan, detener automáticamente y alertar.
- **Backfill**: Script parametrizado para reprocesar períodos históricos completos.

### 7. Monitoreo y Observabilidad

- **Logging Estructurado**: JSON logs con timestamp, pipeline, step, rows_processed, duration.
- **Métricas Prometheus**: latency, rows_processed, errors, quality_score.
- **Alertas**: Fallo de pipeline, calidad < umbral, SLA violado, freshness expirada.
- **Dashboard de Operaciones**: Estado de todos los pipelines en tiempo real.
