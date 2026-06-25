---
name: time-series
description: Bases de datos de series temporales, retention policies, downsampling, continuous aggregates, queries analíticas y optimización de TSDB
---

# Time Series Databases Skill

## Descripción

Esta skill cubre el almacenamiento, consulta y optimización de datos de series temporales generados por dispositivos IoT. Incluye diseño de schemas para InfluxDB y TimescaleDB, políticas de retención, downsampling automático, continuous aggregates, compresión, y técnicas de consulta para dashboards en tiempo real y análisis histórico.

## Contenido

### 1. Time Series Data Characteristics

- **Inmutable**: Los datos una vez escritos no se modifican (solo append).
- **Time-ordered**: Cada punto tiene un timestamp que define su orden.
- **Alta cardinalidad**: Tags con muchos valores únicos (device_id, sensor_type).
- **High write throughput**: Miles a millones de puntos por segundo.
- **Workload**: Escrituras pesadas, lecturas por rangos de tiempo.

### 2. InfluxDB

#### Schema Design
```sql
-- Measurement = tabla lógica
-- Tags = indexed, usados para filtrar y agrupar
-- Fields = valores numéricos, no indexados
-- Time = timestamp (automático, precisión nanosegundo)

CREATE MEASUREMENT telemetry (
  device_id TAG,        -- indexed
  sensor_type TAG,      -- indexed
  location TAG,         -- indexed
  unit TAG,             -- indexed
  value DOUBLE FIELD,   -- no indexado
  quality INTEGER FIELD -- no indexado
)
```

**Reglas de cardinalidad**: Mantener tags < 10, no poner campos de alta cardinalidad como tags (ej: HTTP request IDs van como fields).

#### Retention Policies (InfluxDB v1)
```sql
CREATE RETENTION POLICY "raw_7d" ON "iot_db" DURATION 7d REPLICATION 1 DEFAULT;
CREATE RETENTION POLICY "agg_30d" ON "iot_db" DURATION 30d REPLICATION 1;
```

#### Buckets (InfluxDB v2)
```sql
-- Creamos buckets con retention policies
-- bucket: iot_raw (7d), iot_1min (30d), iot_1hour (1yr)
```

#### Continuous Queries (v1) / Tasks (v2)
```sql
-- Downsampling automático
CREATE CONTINUOUS QUERY "cq_1min" ON "iot_db" 
BEGIN
  SELECT mean("value") as avg, min("value"), max("value"), count("value")
  INTO "agg_30d"."telemetry_1min"
  FROM "raw_7d"."telemetry"
  GROUP BY time(1m), "device_id", "sensor_type"
END
```

### 3. TimescaleDB (PostgreSQL extension)

#### Hypertables
```sql
-- Crear hypertable para telemetría
CREATE TABLE telemetry (
  time        TIMESTAMPTZ NOT NULL,
  device_id   VARCHAR(100) NOT NULL,
  sensor_type VARCHAR(50) NOT NULL,
  unit        VARCHAR(20),
  value       DOUBLE PRECISION,
  quality     INTEGER
);

SELECT create_hypertable('telemetry', 'time');
CREATE INDEX idx_telemetry_device ON telemetry (device_id, time DESC);
CREATE INDEX idx_telemetry_sensor ON telemetry (sensor_type, time DESC);
```

#### Compression
```sql
ALTER TABLE telemetry SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'device_id',
  timescaledb.compress_orderby = 'time DESC'
);
SELECT add_compression_policy('telemetry', INTERVAL '7 days');
```

#### Continuous Aggregates
```sql
CREATE MATERIALIZED VIEW telemetry_1min
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 minute', time) AS bucket,
  device_id,
  sensor_type,
  AVG(value) AS avg,
  MIN(value) AS min,
  MAX(value) AS max,
  LAST(value, time) AS last
FROM telemetry
GROUP BY bucket, device_id, sensor_type;

SELECT add_continuous_aggregate_policy('telemetry_1min',
  start_offset => INTERVAL '3 days',
  end_offset => INTERVAL '1 hour',
  schedule_interval => INTERVAL '1 minute'
);
```

### 4. Estrategia de Retención y Downsampling

| Nivel | Resolución | Retención | Uso |
|-------|-----------|-----------|-----|
| Raw | Original (ej: 1s) | 7 días | Debug, análisis detallado reciente |
| 1-minuto | Promedio por minuto | 30 días | Dashboards operativos diarios/semanales |
| 1-hora | Promedio por hora | 1 año | Tendencias, reporting mensual |
| 1-día | Promedio diario | Forever | ML training, análisis anual |

### 5. Query Optimization

**InfluxDB**:
- Usar time range filters siempre (`WHERE time > now() - 1h`).
- Pre-agregar con continuous queries.
- Evitar `SELECT *` en measurements grandes.
- Ajustar `GROUP BY time()` al nivel de agregación adecuado.

**TimescaleDB**:
- Aprovechar chunk exclusion (filtro por tiempo automático).
- Usar `time_bucket()` en lugar de `date_trunc()`.
- Crear índices compuestos para queries comunes.
- Usar SkipScan para DISTINCT eficiente en alta cardinalidad.

### 6. Queries Comunes IoT

```sql
-- Último valor de cada dispositivo (freshness)
SELECT DISTINCT ON (device_id) device_id, time, value
FROM telemetry
ORDER BY device_id, time DESC;

-- Promedio por hora de la última semana
SELECT time_bucket('1 hour', time) AS hour,
       device_id,
       AVG(value) AS avg_value
FROM telemetry
WHERE time > now() - INTERVAL '7 days'
GROUP BY hour, device_id;

-- Detección de anomalías (desviación > 3 sigma)
WITH stats AS (
  SELECT AVG(value) AS mean, STDDEV(value) AS std
  FROM telemetry
  WHERE device_id = 'sensor-01'
    AND time > now() - INTERVAL '24 hours'
)
SELECT time, value
FROM telemetry, stats
WHERE device_id = 'sensor-01'
  AND time > now() - INTERVAL '1 hour'
  AND ABS(value - mean) > 3 * std;
```
