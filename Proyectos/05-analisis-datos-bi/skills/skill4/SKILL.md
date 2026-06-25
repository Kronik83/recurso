---
name: analytics-engineering
description: dbt, testing de datos, documentación automatizada, linaje, integración continua para datos, mejores prácticas de ingeniería analítica
---

# Analytics Engineering Skill

## Descripción

Esta skill cubre la disciplina de Analytics Engineering, el puente entre data engineering y análisis de datos. Incluye el uso de dbt para transformaciones, testing de datos, documentación automatizada, linaje, CI/CD para datos, y las mejores prácticas para construir una capa analítica confiable, mantenible y gobernada.

## Contenido

### 1. dbt Fundamentals

dbt (data build tool) permite transformar datos dentro del warehouse usando SQL.

**Estructura de proyecto dbt**:
```
project/
├── analyses/          # Queries analíticos ad-hoc
├── data/              # Archivos CSV para seed
├── macros/            # Jinja macros reutilizables
├── models/
│   ├── staging/       # stg_fuente.sql — limpieza básica
│   ├── intermediate/  # int_fuente_entidad.sql — joins, cálculos
│   ├── marts/         # mart_ventas.sql — agregaciones de negocio
│   └── sources.yml    # Definición de fuentes
├── seeds/             # Datos de referencia en CSV
├── tests/             # Tests personalizados
└── dbt_project.yml    # Configuración del proyecto
```

### 2. Materializaciones dbt

| Estrategia | Comportamiento | Uso |
|------------|---------------|-----|
| `view` | CREATE VIEW | Staging, transforms ligeros |
| `table` | DROP + CREATE TABLE | Marts pequeños, lookup tables |
| `incremental` | MERGE/INSERT incremental | Hechos grandes (millones de rows) |
| `ephemeral` | CTE en modelos dependientes | Intermediarios que no persisten |
| `snapshot` | SCD Tipo 2 automático | Dimensiones históricas |

### 3. Testing de Datos con dbt

**Tests genéricos**:
```yaml
models:
  - name: f_ventas
    columns:
      - name: id_venta
        tests:
          - unique
          - not_null
      - name: id_producto
        tests:
          - relationships:
              to: ref('d_producto')
              field: id_producto
      - name: total
        tests:
          - dbt_utils.accepted_range:
              min_value: 0
              max_value: 1000000
```

**Tests singulares**: Consultas SQL en `tests/` que deben retornar 0 filas.
**Tests personalizados**: Macros que definen lógica reutilizable.

### 4. Linaje y Documentación

dbt genera automáticamente el linaje (DAG) de modelos desde las referencias `ref()` y `source()`.

```yaml
# sources.yml
sources:
  - name: erp
    database: prod
    schema: source
    tables:
      - name: pedidos
        description: "Pedidos del sistema ERP"
        columns:
          - name: id_pedido
            description: "Identificador único del pedido"
            tests: [unique, not_null]
          - name: fecha_pedido
            description: "Fecha en que se realizó el pedido"
```

### 5. CI/CD para Datos

Pipeline de CI/CD para proyectos dbt:

```
PR creada → dbt deps → dbt build --select state:modified+ → dbt test --select state:modified+
                                                                                      ↓
                                                                          (PR mergeado)
                                                                              ↓
                                                                    dbt build --full-refresh (prod)
```

- Usar `dbt run --select result:error` para identificar fallos
- dbt artifacts: `manifest.json`, `run_results.json`, `sources.json`
- Comparar estados entre environments con `dbt clone`

### 6. dbt Packages Útiles

| Package | Función |
|---------|---------|
| `dbt_utils` | Tests genéricos, macros de SQL (Pivot, Union, Surrogate Key) |
| `dbt_expectations` | Tests avanzados tipo Great Expectations |
| `dbt_artifacts` | Cargar metadata de dbt en tablas para monitoreo |
| `dbt_profiler` | Perfilar datos: tipos, nulos, cardinalidad |
| `dbt_vault` | Data Vault 2.0 automation |

### 7. Buenas Prácticas

- **Modularidad**: modelos pequeños y específicos. Un modelo = una transformación.
- **Nombramiento**: `stg_fuente_entidad`, `int_fuente_agregacion`, `f_entidad`, `d_entidad`, `mart_dominio`.
- **Documentación**: Siempre describir modelo y cada columna en schema.yml.
- **Testing**: Todo modelo debe tener al menos test de unicidad y not-null en su PK.
- **Versionado**: Usar tags para releases: `v1.0.0`, `v1.1.0`.
- **Selectores**: Usar `dbt build --select tag:diario` para ejecución selectiva.
