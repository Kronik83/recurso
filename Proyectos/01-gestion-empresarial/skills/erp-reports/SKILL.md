---
name: erp-reports
description: Generación de reportes financieros y operativos, diseño de dashboards, exportación de datos, programación de reportes periódicos y visualización de datos.
---

# Skill: Generación de Reportes ERP

## Descripción

Este skill cubre el diseño e implementación del subsistema de reportes del ERP, incluyendo reportes financieros, operativos, dashboards en tiempo real, exportación de datos y programación de reportes periódicos.

## Temas Cubiertos

### 1. Arquitectura de Reportes

- Capa de datos: vistas materializadas y tablas de agregación precalculadas en PostgreSQL
- Capa de servicios: API REST dedicada para reportes (`/api/v1/reportes/{modulo}`) con endpoints específicos
- Capa de presentación: dashboards interactivos con Chart.js / D3.js / Apache ECharts
- Capa de exportación: generación de PDF (JasperReports / ReportLab), Excel (Apache POI / openpyxl), CSV
- Caché multinivel: Redis (resultados frecuentes) + CDN (reportes estáticos pre-generados)

### 2. Reportes Financieros

- **Balance General**: activos, pasivos, capital contable con saldos al periodo. Soporte para comparativa contra periodo anterior y variación porcentual.
- **Estado de Resultados**: ingresos, costos, gastos, utilidad bruta, utilidad operativa, utilidad neta. Desglose por centro de costo y línea de negocio.
- **Flujo de Efectivo**: método directo (cobros/pagos reales) e indirecto (partidas de balance). Proyección a 30/60/90 días basada en cuentas por cobrar/pagar.
- **Reporte de Cuentas por Cobrar antigüedad**: saldos por cliente en buckets (0-30, 31-60, 61-90, 91+ días). Incluye análisis de provisiones.
- **Reporte de Cuentas por Pagar**: programación de pagos por proveedor y fecha de vencimiento.

### 3. Reportes Operativos por Módulo

- **Ventas**: comisiones, cumplimiento de metas, rentabilidad por producto/cliente/vendedor, tendencias, estacionalidad.
- **Compras**: desempeño de proveedores (entregas a tiempo, calidad, precios), ahorros generados.
- **Inventario**: rotación de inventario, productos obsoletos, exactitud de inventario físico vs sistema, valorización (costo promedio, FIFO).
- **RRHH**: costo de nómina por departamento, rotación de personal, ausentismo, horas extras.

### 4. Dashboards en Tiempo Real

- Dashboard de ventas diarias: total, cantidad de pedidos, ticket promedio, cliente del día
- Dashboard de producción: órdenes en progreso, completadas, atrasadas, eficiencia
- Dashboard financiero: saldo bancario, cuentas por cobrar, cuentas por pagar, flujo del día
- Dashboard de almacén: nivel de stock general, alertas de stock bajo/máximo, recepciones del día
- Actualización vía WebSockets (Spring WebSocket / Django Channels) para datos en vivo

### 5. Programación y Distribución de Reportes

- Programación con cron jobs / Quartz Scheduler / Celery Beat
- Formatos de salida configurables por reporte: PDF, Excel, CSV, HTML
- Distribución automática por email con reporte adjunto y cuerpo HTML
- Destinos: usuarios específicos, roles, grupos de distribución
- Retención de reportes generados: N últimas versiones, limpieza automática

### 6. Parámetros y Filtros

- Filtros comunes: rango de fechas, módulo, estado, usuario, cliente/proveedor
- Parámetros avanzados: centro de costo, sucursal, línea de negocio, proyecto
- Filtros guardados: usuarios pueden guardar combinaciones de filtros como vistas
- Drill-down: clic en una métrica para ver el detalle de las transacciones que la componen
- Exportación del reporte filtrado manteniendo los parámetros aplicados

### 7. Rendimiento en Reportes

- Límite de resultados por consulta: máximo 10,000 registros en consultas directas
- Paginación con cursor para conjuntos mayores
- Timeout configurable por tipo de reporte (30s operativos, 5min financieros mensuales)
- Vistas materializadas con refresco programado para reportes predecibles
- Procesamiento asíncrono con notificación (WebSocket/email) para reportes pesados
- Compresión de datos históricos: agregación mensual después de 12 meses
