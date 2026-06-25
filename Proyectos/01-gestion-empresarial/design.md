# Diseño Arquitectónico - Sistema de Gestión Empresarial (ERP/CRM)

## Visión General

Sistema ERP/CRM modular diseñado para gestionar integralmente las operaciones de una empresa mediana. 
La arquitectura sigue un patrón de microservicios por módulo de negocio, con una base de datos centralizada 
PostgreSQL que utiliza esquemas separados por módulo para garantizar aislamiento y rendimiento.

### Stack Tecnológico

| Componente | Tecnología | Justificación |
|---|---|---|
| Backend | Java 17 / Spring Boot 3.x | Madurez, transaccional, ecosistema empresarial |
| Frontend | React 18 + TypeScript + Redux Toolkit | Rendimiento, tipado estático, comunidad |
| Base de Datos | PostgreSQL 16 | Soporte transaccional, JSONB, particionamiento |
| APIs | REST + GraphQL (lecturas complejas) | Estandarización, flexibilidad en consultas |
| Cache | Redis 7 | Sesiones, caché de consultas frecuentes |
| Mensajería | RabbitMQ | Comunicación asíncrona entre módulos |
| CI/CD | Jenkins + Docker + Kubernetes | Despliegue continuo empresarial |

## Diagrama de Módulos y Relaciones

```
┌───────────────────────────────────────────────────────────────┐
│                        SISTEMA ERP/CRM                        │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │
│  │  VENTAS   │  │  COMPRAS  │  │INVENTARIO │  │FACTURACIÓN│   │
│  │           │  │           │  │           │  │           │   │
│  │ CRM       │  │ Órdenes   │  │ Stock     │  │ Facturas  │   │
│  │ Cotización│  │Requisición│  │ Almacenes │  │ NC/ND     │   │
│  │ Pedidos   │  │ Proveed.  │  │ Kárdex    │  │ CFDI      │   │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘   │
│        └──────────────┴──────────────┴──────────────┘         │
│                           │                                   │
│              ┌────────────┴────────────┐                      │
│              │                         │                      │
│  ┌───────────▼──┐              ┌───────▼────────┐             │
│  │  CONTABILIDAD│              │      RRHH      │             │
│  │              │              │                │             │
│  │ Pólizas      │              │ Empleados      │             │
│  │ Mayor        │              │ Nóminas        │             │
│  │ Balance      │              │ Asistencias    │             │
│  │ Impuestos    │              │ Vacaciones     │             │
│  └──────────────┘              └────────────────┘             │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  MÓDULOS TRANSVERSALES                  │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │  │
│  │  │ USUARIOS │ │ AUDITORÍA│ │ REPORTES │ │  CONFIG  │    │  │
│  │  │ RBAC     │ │ LOGS     │ │ BI       │ │ Param.   │    │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘    │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Modelo de Datos Maestros

### Entidades Principales por Módulo

**Ventas/CRM:**
- `ven_cliente`: id, nombre, rfc, email, teléfono, dirección, límite_crédito, saldo, clasificación
- `ven_contacto`: id, cliente_id, nombre, cargo, email, teléfono, es_principal
- `ven_cotizacion`: id, cliente_id, fecha, vigencia, subtotal, impuestos, total, estado, usuario_id
- `ven_cotizacion_partida`: id, cotización_id, producto_id, cantidad, precio_unitario, descuento, importe
- `ven_pedido`: id, cotización_id, cliente_id, fecha, estado, total, usuario_id
- `ven_pedido_partida`: id, pedido_id, producto_id, cantidad, precio, importe, cantidad_surtida

**Compras:**
- `com_proveedor`: id, nombre, rfc, dirección, email, teléfono, plazo_entrega, clasificación
- `com_requisicion`: id, fecha, solicitante_id, departamento, estado, observaciones
- `com_requisicion_partida`: id, requisición_id, producto_id, cantidad, fecha_requerida
- `com_orden_compra`: id, proveedor_id, fecha, estado, subtotal, impuestos, total, usuario_id
- `com_orden_compra_partida`: id, orden_id, producto_id, cantidad, precio_unitario, importe
- `com_recepcion`: id, orden_compra_id, fecha, almacen_id, usuario_id, estado

**Inventario:**
- `inv_producto`: id, código, nombre, descripción, unidad_medida, categoría_id, precio_costo, precio_venta, stock_min, stock_max, ubicación
- `inv_categoria`: id, nombre, descripción, categoria_padre_id
- `inv_almacen`: id, nombre, código, ubicación, responsable_id
- `inv_kardex`: id, producto_id, almacen_id, tipo_movimiento, cantidad, costo_unitario, saldo, referencia, fecha, usuario_id
- `inv_inventario_fisico`: id, almacen_id, fecha, estado, usuario_id

**Facturación:**
- `fac_factura`: id, pedido_id, cliente_id, fecha, subtotal, impuestos, total, uuid_cfdi, estado, serie, folio
- `fac_factura_partida`: id, factura_id, producto_id, cantidad, precio_unitario, importe, impuesto
- `fac_nota_credito`: id, factura_id, cliente_id, fecha, importe, motivo, estado
- `fac_pago`: id, factura_id, fecha, monto, metodo_pago, referencia, usuario_id

**RRHH:**
- `rrhh_empleado`: id, código, nombre, apellidos, email, departamento_id, puesto_id, fecha_ingreso, salario, estado
- `rrhh_departamento`: id, nombre, codigo, responsable_id
- `rrhh_puesto`: id, nombre, descripción, salario_min, salario_max, departamento_id
- `rrhh_asistencia`: id, empleado_id, fecha, hora_entrada, hora_salida, tipo_jornada
- `rrhh_nomina`: id, empleado_id, periodo_inicio, periodo_fin, sueldo_base, deducciones, percepciones, neto, estado
- `rrhh_vacacion`: id, empleado_id, fecha_inicio, fecha_fin, días, autorizada_por, estado

**Contabilidad:**
- `con_cuenta`: id, código, nombre, tipo, nivel, cuenta_padre_id, naturaleza
- `con_poliza`: id, tipo, fecha, concepto, modulo_origen, referencia_id, usuario_id, estado
- `con_poliza_partida`: id, poliza_id, cuenta_id, debe, haber, concepto
- `con_periodo_contable`: id, año, mes, estado (abierto/cerrado), fecha_cierre

## Flujo de Ciclo de Venta

```
CLIENTE → COTIZACIÓN → APROBACIÓN → PEDIDO → SURTIDO → FACTURA → COBRO
```

1. **Cotización**: El agente de ventas crea una cotización a partir de los requerimientos del cliente. Se calculan precios, descuentos, impuestos y condiciones de pago. La cotización tiene vigencia (generalmente 30 días).
2. **Aprobación de Crédito**: Si el monto excede el límite del cliente o hay políticas especiales, se requiere aprobación de un supervisor. Se verifica saldo, historial de pagos y disponibilidad de crédito.
3. **Pedido**: El cliente acepta la cotización y se genera el pedido. Se reserva inventario automáticamente. Si no hay suficiente stock, se genera una requisición de compra automática o se programa la producción.
4. **Surtido**: El almacén prepara y surte los productos del pedido. Se registra el movimiento en el kárdex de inventario (costo promedio ponderado). El pedido pasa a estado "surtido parcial" o "surtido completo".
5. **Facturación**: Se genera la factura (CFDI en México) a partir del pedido surtido. Se timbra fiscalmente y se envía al cliente por email. Se registra la cuenta por cobrar.
6. **Cobro**: Se registra el pago, se aplica a la factura correspondiente y se actualiza el saldo del cliente. Si hay pagos múltiples, se aplica el método de amortización (FIFO por antigüedad de facturas).

## Flujo de Ciclo de Compra

```
REQUISICIÓN → SOLICITUD COTIZACIÓN → ORDEN COMPRA → RECEPCIÓN → FACTURA PROVEEDOR → PAGO
```

1. **Requisición**: Un departamento o almacén genera una requisición de compra cuando el stock baja del mínimo o se necesita un producto no inventariable. Se especifican cantidades, fechas requeridas y justificación.
2. **Solicitud de Cotización**: El departamento de compras solicita cotizaciones a proveedores seleccionados (mínimo 3 para compras mayores a cierto umbral). Se comparan precios, tiempos de entrega y condiciones.
3. **Orden de Compra**: Se genera la orden de compra al proveedor seleccionado. Debe ser aprobada según el monto (escalas de autorización). Se envía al proveedor y se da seguimiento.
4. **Recepción**: Al llegar la mercancía, almacén verifica cantidades, calidad y condiciones. Se registra la recepción y se actualiza el kárdex. Si hay diferencias, se genera una nota de discrepancia.
5. **Factura del Proveedor**: Se coteja la factura del proveedor contra la orden de compra y la recepción (match de 3 vías: precio, cantidad, producto). Si coincide, se registra la cuenta por pagar.
6. **Pago**: Se programa el pago según las condiciones acordadas (crédito, contado, anticipo). Se registra la salida de efectivo y se actualiza el saldo del proveedor.

## Estrategia de Seguridad y Auditoría

### RBAC (Role-Based Access Control)

Se implementa un sistema de roles jerárquicos con herencia de permisos:

```
ADMIN (acceso total)
└── GERENTE (acceso a reportes y aprobaciones de su área)
    └── SUPERVISOR (operaciones y consultas de su módulo)
        └── OPERADOR (CRUD básico en módulos asignados)
            └── CONSULTA (solo lectura)
```

### Matriz de Permisos por Módulo

| Operación | ADMIN | GERENTE | SUPERVISOR | OPERADOR | CONSULTA |
|---|---|---|---|---|---|
| Crear/Editar | ✓ | ✓ | ✓ (su módulo) | ✓ (asignado) | - |
| Aprobar | ✓ | ✓ | ✓ (límite) | - | - |
| Cancelar | ✓ | ✓ | - | - | - |
| Consultar | ✓ | ✓ | ✓ | ✓ | ✓ |
| Reportes | ✓ | ✓ | ✓ (su módulo) | ✓ (básicos) | - |
| Configurar | ✓ | - | - | - | - |
| Auditoría | ✓ | ✓ (su área) | - | - | - |

### Segregación de Funciones (SoD)

Las siguientes combinaciones de roles están prohibidas:
- Quien crea una requisición NO puede aprobarla
- Quien autoriza la compra NO puede recibir la mercancía
- Quien cobra NO puede conciliar cuentas
- Quien registra nómina NO puede autorizar pagos de nómina

### Auditoría de Datos Sensibles

Se auditan obligatoriamente todas las operaciones sobre:
- Precios de venta y costo
- Salarios y percepciones
- Datos bancarios de clientes y proveedores
- Límites de crédito
- Descuentos especiales mayores al 10%
- Cancelaciones de facturas y notas de crédito

La estructura de la tabla de auditoría es inmutable (append-only) y se respalda diariamente en almacenamiento separado.
