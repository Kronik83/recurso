---
name: data-warehouse
description: Diseño de star schema, slow changing dimensions, tablas de hechos, optimización de consultas en data warehouses modernos
---

# Data Warehouse Design Skill

## Descripción

Esta skill cubre el diseño e implementación de data warehouses relacionales siguiendo metodologías Kimball e Inmon. Incluye modelado dimensional, estrategias SCD, particionamiento, indexing, y optimización para consultas analíticas en motores como Snowflake, BigQuery, Redshift y ClickHouse.

## Contenido

### 1. Modelado Dimensional

El modelado dimensional es la técnica central del data warehousing. Se basa en dos tipos de tablas:

- **Tablas de Hechos (Fact Tables)**: Contienen métricas cuantitativas y claves foráneas a dimensiones. La granularidad debe ser explícita y bien documentada.
- **Tablas de Dimensiones (Dimension Tables)**: Contienen atributos descriptivos que proveen contexto a los hechos. Deben ser desnormalizadas para rendimiento en consultas.

#### Star Schema
```
f_ventas (hecho)
├── id_tiempo → d_tiempo
├── id_producto → d_producto
├── id_cliente → d_cliente
├── id_tienda → d_tienda
├── cantidad (métrica aditiva)
├── precio_unitario (métrica aditiva)
└── total (métrica aditiva)
```

#### Snowflake Schema
Similar a star pero con dimensiones normalizadas. Ej: `d_producto` se divide en `d_producto`, `d_categoria`, `d_marca`. Útil cuando hay jerarquías profundas, pero añade joins.

### 2. Slow Changing Dimensions (SCD)

| Tipo | Comportamiento | Uso |
|------|---------------|-----|
| Tipo 0 | Los atributos nunca cambian | Fechas, datos inmutables |
| Tipo 1 | Se sobreescribe el valor anterior | Correcciones, atributos no históricos |
| Tipo 2 | Se crea una nueva versión (nuevo row) | Atributos con tracking histórico requerido |
| Tipo 3 | Se mantiene valor original y actual en columnas | Cambios "anterior/actual" simples |

Implementación Tipo 2:
```sql
SELECT
    id_cliente,
    nombre,
    ciudad,
    valid_from,
    LEAD(valid_from) OVER (PARTITION BY business_key ORDER BY valid_from) as valid_to,
    CASE WHEN LEAD(valid_from) OVER (PARTITION BY business_key ORDER BY valid_from) IS NULL THEN TRUE ELSE FALSE END as is_current
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY business_key ORDER有效的_by cambiado) as rn
    ...
)
```

### 3. Tablas de Hechos Especiales

- **Factless Facts**: Tabla de hechos sin métricas, solo claves foráneas. Modelan coberturas, elegibilidades, eventos.
- **Accumulating Snapshot**: Una fila por proceso que se actualiza a medida que avanza. Ej: orden → picking → envío → entrega.
- **Periodic Snapshot**: Instantánea al final de cada período. Ej: saldos diarios de cuenta.
- **Transactional**: Una fila por transacción. La más común y flexible.

### 4. Técnicas de Optimización

- **Particionamiento**: Por fecha (columnar) o por rango (dimensional). Facilita pruning y eliminación de particiones.
- **Clustering/Ordering**: Ordenar datos por columnas de filtro frecuentes.
- **Materialized Views**: Vistas precomputadas para agregaciones comunes.
- **Columnar Storage**: Columnas comprimidas por separado, sólo leer las necesarias.
- **Sort Key / Dist Key (Redshift)**: Distribuir datos uniformemente y ordenar por columnas de join.

### 5. Buenas Prácticas

- Usar surrogate keys (auto-incrementales) como PK de dimensiones.
- Documentar granularidad de cada hecho explícitamente.
- Evitar NULLs en columnas de dimensión. Usar "Unknown" o "N/A" con valor por defecto.
- Prefijar nombres: `f_` para hechos, `d_` para dimensiones, `stg_` para staging, `int_` para intermediate.
- Las dimensiones deben ser conformadas (compartidas entre hechos) para mantener consistencia.
