# AGENTS.md — Sistema de Análisis de Datos y Business Intelligence

## Reglas y Convenciones del Proyecto

### Pipelines ETL/ELT con Validación de Calidad de Datos
- Todo pipeline debe incluir una etapa de validación de calidad de datos antes de cargar en staging. Implementar checks de nulls, duplicados, rangos, tipos y unicidad usando Great Expectations o dbt tests.
- Los pipelines deben ser idempotentes. Reprocesar un período debe producir el mismo resultado sin duplicar datos.
- Documentar el linaje de cada columna desde origen hasta destino usando `sources.yml` y `exposures.yml` de dbt.
- Implementar logging estructurado en cada paso: extract, validate, transform, load. Usar schemas JSON para uniformidad.
- Todo pipeline de producción debe tener un SLA documentado con alertas en caso de fallo o retraso.

### Modelos Dimensionales (Star Schema, Snowflake)
- Preferir star schema sobre snowflake por simplicidad de consultas y rendimiento en BI. Solo usar snowflake cuando el nivel de granularidad lo justifique.
- Las tablas de hechos deben tener una granularidad explícita documentada en la metadata. Una fila por transacción, evento o período.
- Las dimensiones deben manejarse con SCD Tipo 2 por defecto (versión histórica con `valid_from`, `valid_to`, `is_current`). Solo usar Tipo 0 o 1 cuando el negocio lo exija explícitamente.
- Toda dimensión debe tener una surrogate key auto-generada y la business key original.
- Las métricas en tablas de hechos deben ser aditivas, semi-aditivas o no aditivas, documentando su tipo en el modelo.

### Transformaciones con dbt o SQL
- Escribir transformaciones en dbt con modelos modulares: staging → intermediate → fact/dim → marts.
- Usar `ref()` y `source()` en lugar de nombres de tabla duros.
- Cada modelo debe tener un test de unicidad y not-null en su primary key.
- Documentar cada columna con descripción, tipo de datos, y ejemplo en el schema.yml.
- Las macros deben ir en `macros/` con nombres descriptivos y tests unitarios.

### Orquestación con Airflow/Prefect
- Cada DAG/flow debe representar un proceso de negocio completo, no una tabla individual.
- Usar tags para clasificar DAGs: `etl`, `quality`, `reporting`, `ml`.
- Implementar retry con backoff exponencial y dead-letter queues para fallos persistentes.
- Las tareas deben ser idempotentes y reentrantes.
- Notificar a los canales correspondientes (Slack/PagerDuty) en cada fallo de tarea.
- Versionar los DAGs en el repositorio y usar `DagBag` para cargar solo archivos `.py` válidos.

### Visualización de Datos y Diseño de Dashboards
- Todo dashboard debe tener un propósito claro y una audiencia definida. No crear dashboards sin un caso de uso.
- Seguir jerarquía visual: KPI principal arriba a la izquierda, filtros globales, contexto temporal, drill-down.
- Usar colores semánticos consistentes. Preferir paletas daltónicas (ColorBrewer, IBM Carbon).
- Los gráficos deben tener títulos, ejes etiquetados y tooltips informativos. Sin adornos innecesarios (3D, sombras).
- Máximo 5-7 métricas por dashboard para evitar sobrecarga cognitiva.
- Documentar cada dashboard con su source de datos, frecuencia de actualización y definiciones de métricas.

### Versionado de Modelos y Datos
- Los modelos SQL/dbt se versionan con git. Usar branches por feature y PRs con revisión.
- Para datasets grandes, usar DVC o LakeFS para versionar datos junto con el código.
- Los schemas de tablas deben versionarse con migraciones en `migrations/` usando Alembic o similar.
- Cada release debe etiquetarse con semver y tener un changelog de cambios de esquema y datos.

### Testing de Datos (Expectativas, Restricciones)
- Implementar tests de calidad en 3 capas: source, staging, y consumo (marts).
- Usar dbt tests para: uniqueness, not-null, accepted-values, relationships, custom tests.
- Además de dbt, integrar Great Expectations para expectativas complejas (distribuciones, correlaciones, volúmenes).
- Cada pipeline debe pasar un conjunto mínimo de tests antes de considerar exitosa la ejecución.
- Mantener un dashboard de calidad de datos que muestre % de tests pasando, tendencias y excepciones.

### Stack y Convenciones Técnicas
- Python 3.11+, tipado estricto con `mypy --strict`.
- Usar `pydantic` para validación de configuraciones y schemas de datos.
- SQL formateado con `sqlfluff` siguiendo estilo dbt (capitalización UPPER para keywords).
- Tests unitarios con `pytest`, tests de integración con `pytest-dbt`.
- Documentación de API y modelos con `mkdocs` y `mkdocs-material`.
- Contenedores Docker con multi-stage builds y escaneo de vulnerabilidades (Trivy).
