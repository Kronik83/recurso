---
name: erp-database
description: Esquemas SQL para módulos ERP, diseño de transacciones ACID, optimización de consultas y reporting. Cubre modelado de datos normalizado, particionamiento, índices y vistas materializadas.
---

# Skill: Diseño de Base de Datos ERP

## Descripción

Este skill proporciona las guías y patrones para el diseño e implementación de la base de datos del sistema ERP/CRM. Cubre desde el modelado conceptual hasta la optimización de consultas para reportes financieros y operativos.

## Temas Cubiertos

### 1. Modelado de Datos Normalizado

- Diseño en Tercera Forma Normal (3FN) con desnormalización controlada para reporting
- Esquemas separados por módulo (`ven_`, `com_`, `inv_`, `fac_`, `rrhh_`, `con_`)
- Uso de tipos de datos PostgreSQL: NUMERIC(18,2) para montos, UUID para IDs, TIMESTAMPTZ para fechas, JSONB para configuraciones flexibles
- Constraints CHECK para validación en base de datos (ej. `estado IN ('activo', 'inactivo', 'bloqueado')`)
- Índices compuestos para consultas frecuentes por módulo+estado+fecha

### 2. Transacciones ACID en PostgreSQL

- Aislamiento READ_COMMITTED para operaciones generales, SERIALIZABLE para operaciones financieras críticas
- Patrón de bloqueo optimista con versión (columna `version` tipo INTEGER) para entidades con alta concurrencia
- Savepoints para transacciones largas con rollback parcial
- Advisory locks para procesos batch (cierres contables, generación de nómina)
- Estrategia de retry con backoff exponencial para deadlocks (código 40P01)

### 3. Particionamiento de Tablas

- Particionamiento por rango en tablas de alta volumetría: `ven_pedido`, `fac_factura`, `con_poliza` (por mes/año)
- Particionamiento por lista en tablas con segmentación natural: `inv_kardex` (por almacén), `rrhh_nomina` (por tipo)
- Uso de inheritance para tablas de auditoría con rotación mensual
- Estrategia de attach/detach para carga de datos históricos

### 4. Vistas Materializadas para Reporting

- `vw_ventas_diarias`: agregación por día, cliente, producto (refresco diario)
- `vw_saldos_clientes`: saldo actual, límite, días de atraso (refresco horario)
- `vw_inventario_valorizado`: stock actual con costo promedio (refresco en cada movimiento)
- `vw_flujo_efectivo`: ingresos/egresos proyectados (refresco programado cada 6 horas)
- Índices únicos sobre columnas de agregación para refresco concurrente (CONCURRENTLY)

### 5. Optimización de Consultas

- Uso de EXPLAIN ANALYZE para identificación de cuellos de botella
- Patrones de consulta optimizados: JOINs con índices, subconsultas correlacionadas vs CTEs
- Estrategias de paginación: keyset pagination (cursor-based) para tablas grandes
- Uso de BRIN indexes en tablas con datos ordenados temporalmente
- Tablas temporales para reportes complejos con múltiples agregaciones

### 6. Estrategias de Migración

- Migraciones versionadas con Flyway (Java) o Django migrations (Python)
- Naming de migraciones: `V{version}__{descripcion}.sql`
- Migraciones siempre rollbackeables: incluir `-- DOWN` statements
- Validación pre-migración: verificar constraints y datos existentes
- Separación de migraciones por módulo para despliegues independientes
