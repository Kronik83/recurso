# Design Document — Sistema de Análisis de Datos y Business Intelligence

## Visión del Sistema de BI

Plataforma unificada de análisis de datos que permite a la organización tomar decisiones basadas en datos mediante pipelines ETL/ELT automatizados, modelos dimensionales robustos, dashboards interactivos y capacidades de machine learning predictivo. El sistema está diseñado para escalar desde decenas de gigabytes hasta terabytes, con soporte para múltiples fuentes de datos y consumidores simultáneos.

### Principios de Diseño
1. **Data as a Product**: Cada dataset es un producto con dueño, SLA y calidad garantizada.
2. **Inmediatez con Consistencia**: Priorizar frescura de datos sin sacrificar precisión.
3. **Gobierno Integrado**: Linaje, catálogo y calidad embebidos en el pipeline.
4. **Autoservicio**: Permitir que analistas creen sus propias consultas y dashboards sobre datasets curados.

---

## Arquitectura de Capas

```
┌──────────────────────────────────────────────────────────────┐
│                      CAPA DE CONSUMO                         │
│  Dashboards (Power BI/Tableau)  |  APIs (REST/GraphQL)       │
│  Notebooks (Jupyter)            |  Reportes (PDF/Excel)      │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                   CAPA DE MART                               │
│  Marts de negocio: ventas, finanzas, operaciones, RRHH       │
│  Agregaciones precomputadas para rendimiento                 │
│  Vistas específicas por departamento                         │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                  CAPA DE WAREHOUSE                           │
│  Star Schema: tablas de hechos + dimensiones conformadas     │
│  SCD Tipo 2 para dimensiones históricas                      │
│  Particionado por fecha, clustering por business keys        │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                   CAPA DE STAGING                            │
│  Raw data en formato original (JSON, CSV, Parquet)           │
│  Validación y profiling de calidad                           │
│  Zona de aterrizaje para datos crudos                        │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                 CAPA DE EXTRACCIÓN                           │
│  Fuentes: APIs REST, bases de datos (MySQL, Postgres, SQLS)  │
│  Streams: Kafka, Kinesis, Event Hubs                         │
│  Archivos: S3, GCS, SFTP, SharePoint                         │
└──────────────────────────────────────────────────────────────┘
```

### Descripción de Capas

| Capa | Almacenamiento | Transformación | Actualización |
|------|---------------|----------------|---------------|
| Extraction | Buffer temporal (S3/ADLS) | Airbyte / Fivetran | Streaming / Batch |
| Staging | Raw Zone (Parquet) | Validación + profiling | Batch horario |
| Warehouse | Data Warehouse (Snowflake/BQ/Redshift) | dbt models | Batch diario / Incremental |
| Mart | Data Warehouse o Cube | dbt + vistas materializadas | Batch diario o bajo demanda |
| Consumption | Power BI / Tableau / API | Medidas DAX / MDX | Refresco programado |

---

## Modelo Dimensional

### Tablas de Hechos

| Hecho | Granularidad | Métricas | Dimensiones |
|-------|-------------|----------|-------------|
| `f_ventas` | Transacción (línea de pedido) | cantidad, precio_unitario, descuento, total | tiempo, producto, cliente, tienda, empleado |
| `f_inventario` | Diario por producto | stock, recibido, vendido, ajustado | tiempo, producto, almacén |
| `f_finanzas` | Asiento contable | monto, debe, haber, saldo | tiempo, cuenta, centro_costo, entidad |
| `f_eventos_web` | Evento (click, pageview) | duración, scroll_depth, nb_clicks | tiempo, usuario, página, dispositivo, campaña |
| `f_predicciones_ml` | Predicción diaria | score_predicho, intervalo_confianza, feature_importancia | tiempo, entidad_predicha, modelo |

### Dimensiones Conformadas (Shared Across Facts)

| Dimensión | Atributos Clave | SCD | Estrategia |
|-----------|----------------|-----|------------|
| `d_tiempo` | fecha, año, trimestre, mes, semana, día, festivo | Tipo 0 | Pre-generada 10 años |
| `d_producto` | sku, nombre, categoría, subcategoría, marca, precio_actual | Tipo 2 | Histórico por cambios de atributos |
| `d_cliente` | id_cliente, nombre, segmento, región, cohorte | Tipo 2 | Merge con upsert |
| `d_tienda` | id_tienda, nombre, dirección, zona, tipo | Tipo 1 | Directo desde source |
| `d_empleado` | id_empleado, nombre, departamento, cargo, gerente | Tipo 2 | Jerarquía recursiva |

### Métricas y KPIs

| Métrica | Tipo | Fórmula | Frecuencia |
|---------|------|---------|------------|
| Ingresos Totales | Aditiva | SUM(precio_unitario * cantidad) | Tiempo real / Diario |
| Margen Bruto (%) | No aditiva | (ingresos - costo) / ingresos | Diario / Semanal |
| Churn Rate | Semi-aditiva | clientes_perdidos / clientes_totales | Mensual |
| Customer LTV | No aditiva | AVG(ingreso_total_por_cliente) | Mensual |
| Stock Turnover | Semi-aditiva | COGS / inventario_promedio | Semanal |
| Tasa de Conversión | No aditiva | conversiones / visitas * 100 | Diario |
| NPS | No aditiva | AVG(puntuación_nps) | Mensual |

---

## Flujo ETL/ELT

### Extracción
```
Fuente → CDC (Debezium) → Kafka → Airbyte → Staging (Parquet)
Fuente → API REST → Airbyte (incremental) → Staging
Fuente → Batch (SQL dump) → Airflow → Staging (CSV → Parquet)
```

### Limpieza y Validación
1. **Schema Validation**: Verificar tipos, nullabilidad, cardinalidad contra esquema esperado.
2. **Data Quality**: Great Expectations suite (expectativas de columna, tabla, cross-table).
3. **Deduplicación**: Eliminar filas duplicadas usando row_number() sobre business key.
4. **Estandarización**: Normalizar formatos de fecha, moneda, unidades, texto (UTF-8, lowercase).
5. **Enriquecimiento**: Joins con tablas de referencia (geocodificación, categorización).

### Transformación (dbt)
```
stg_fuente.sql          → Limpieza básica, casting, renombre
int_fuente_entidad.sql  → Joins, cálculos intermedios
f_hecho.sql             → Agregación a granularidad del hecho
d_dimension.sql         → SCD lógica, surrogate keys
mart_ventas.sql         → Agregaciones por dimensión de negocio
```

### Carga
- **Full Refresh**: Para dimensiones pequeñas o recalibraciones.
- **Incremental (Merge)**: Para hechos con `updated_at` o CDC.
- **Append-only**: Para hechos de eventos inmutables (logs, transacciones).

---

## Estrategia de Actualización

### Batch Programado
- **Horario**: Pipelines de urgencia cada hora (datos de operaciones).
- **Diario**: La mayoría de pipelines (ventas, finanzas). Ventana 00:00-06:00.
- **Semanal**: Agregaciones pesadas, recálculo de modelos ML, full refreshes.
- **Mensual**: Cierres contables, reporting regulatorio, purga de staging.

### Incremental
- Tablas con `updated_at` timestamp. Procesar solo registros desde la última watermark.
- CDC (Change Data Capture) con Debezium + Kafka para fuentes transaccionales.
- Usar `dbt incremental` con estrategias `merge` o `insert_overwrite`.

### Streaming (Tiempo Real)
- Para dashboards operativos en vivo y alertas.
- Kafka Streams / Spark Structured Streaming para agregaciones en ventanas de tiempo.
- Latencia objetivo: < 5 segundos desde fuente a dashboard.
- Almacenamiento en tablas de hechos separadas (`f_eventos_streaming`).

---

## Gobierno de Datos y Linaje

### Catálogo de Datos
- Usar **dbt Docs** como catálogo técnico con descripciones, tests y linaje línea a línea.
- Integrar con **DataHub** o **Amundsen** para descubrimiento de datasets.
- Todo dataset debe tener: owner, dominio, descripción de negocio, frecuencia, SLA.
- Etiquetar datos sensibles (PII, financieros, críticos) para control de acceso.

### Linaje de Datos
- dbt genera linaje columna a columna desde source hasta exposure.
- En Airflow/Prefect, tracking de ejecuciones con OpenLineage + Marquez.
- Para dashboards, extraer linaje desde Power BI (XMLA endpoint) o Tableau (Metadata API).

### Control de Acceso
- Row-level security (RLS) en tablas de hechos por región/entidad.
- Column-level security para datos sensibles (enmascaramiento en staging).
- Roles: `analyst` (lectura en marts), `engineer` (lectura+escritura en staging+warehouse), `admin` (full access).

### SLA y Observabilidad
- Métricas de pipeline: duración, rows procesados, rows rechazados, % calidad.
- Alertas en: fallo de pipeline, calidad por debajo de umbral (>5% registros inválidos), latencia excedida.
- Dashboard de operaciones: estado de DAGs, freshness de tablas, tendencias de calidad.

---

## Stack Tecnológico Detallado

| Componente | Tecnología | Justificación |
|-----------|-----------|---------------|
| Lenguaje principal | Python 3.11 | Ecosistema datos dominante |
| Procesamiento batch | Spark / Pandas (según escala) | Big data vs tamaño medio |
| Almacenamiento | Snowflake / BigQuery / Redshift | Según cloud provider |
| Transformación | dbt core | SQL-first, git-friendly, testable |
| Orquestación | Airflow / Prefect | DAGs complejos, retry, monitoreo |
| Streaming | Kafka + Kafka Streams / Spark Streaming | Datos en tiempo real |
| Calidad datos | Great Expectations + dbt tests | Cobertura completa |
| Visualización | Power BI / Tableau + superset | BI estándar de industria |
| Infraestructura | Docker + Kubernetes | Portabilidad, escalabilidad |
| Versionado datos | DVC / LakeFS | Git-like para datasets |
| Catálogo | dbt-docs + DataHub | Linaje + descubrimiento |
