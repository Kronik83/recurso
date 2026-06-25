---
description: Sistema de Gestión Empresarial ERP/CRM - Reglas y convenciones del proyecto
mode: auto
temperature: 0.3
steps:
  - Leer y comprender la arquitectura modular del sistema
  - Identificar el módulo afectado antes de realizar cambios
  - Validar que los cambios cumplan con las reglas de transacciones ACID
  - Verificar la seguridad RBAC y segregación de funciones
  - Ejecutar pruebas unitarias y de integración antes de finalizar
permission: full
---

# Reglas del Proyecto ERP/CRM

## Arquitectura Modular

El sistema se organiza en módulos independientes con comunicación a través de APIs internas. Cada módulo reside en su propio paquete o directorio:

```
modulos/
├── ventas/
├── compras/
├── inventario/
├── facturacion/
├── rrhh/
├── contabilidad/
├── usuarios/
└── auditoria/
```

- Los módulos NO deben compartir entidades JPA/Django Models directamente
- La comunicación entre módulos debe hacerse mediante servicios/interfaces expuestos
- Cada módulo tiene su propio subconjunto de base de datos (esquema separado en PostgreSQL)

## Transacciones ACID

Toda operación crítica debe ejecutarse dentro de una transacción gestionada:

- Usar `@Transactional` en Spring o `transaction.atomic()` en Django para operaciones que afectan múltiples tablas
- Las transacciones que abarcan múltiples módulos deben implementarse con Sagas o transacciones distribuidas
- En operaciones financieras, implementar doble validación (create + confirm) dentro de la misma transacción
- Nunca dejar una operación a medias: si falla una parte, debe revertirse todo

## Seguridad por Roles (RBAC)

- Implementar control de acceso basado en roles con herencia de permisos
- Roles definidos: ADMIN, GERENTE, SUPERVISOR, OPERADOR, CONSULTA
- Cada endpoint/API debe validar permisos mediante anotaciones/decoradores
- Los datos sensibles (nóminas, precios de costo) deben tener protección adicional a nivel de campo
- La segregación de funciones impide que un mismo usuario cree y apruebe una misma transacción

## Auditoría de Cambios

- Todas las operaciones CRUD sobre datos sensibles deben registrarse en la tabla de auditoría
- Campos obligatorios en auditoría: usuario, fecha, tipo_operacion, entidad, id_registro, valor_anterior, valor_nuevo, direccion_ip
- Las tablas de auditoría son de solo apéndice (nunca se modifican ni eliminan registros)
- Los reportes financieros deben incluir sello de auditoría con timestamp y usuario generador

## Convenciones de Naming

- **Java/Spring Boot**: `entidadService`, `entidadRepository`, `entidadController`, `entidadDTO`
- **Python/Django**: `entidad_service`, `entidad_repository`, `entidad_viewset`, `entidad_serializer`
- **Base de datos**: `mod_entidad` (prefijo del módulo), `mod_entidad_auditoria`
- **APIs REST**: `/api/v1/{modulo}/{recurso}`, versionado desde la ruta
- **React Componentes**: `ModuleName/ComponentName.tsx`, `ModuleName/hooks/useComponentName.ts`

## Testing

- **Unitario**: Cobertura mínima del 85% en servicios y lógica de negocio
- **Integración**: Pruebas de integración entre módulos vecinos (ventas↔facturación, compras↔inventario)
- **Módulos**: Pruebas de módulo completo con base de datos de prueba (H2 en memoria / SQLite)
- Toda corrección de bug debe incluir una prueba que reproduzca el error antes del fix
- Los fixtures de prueba deben cargarse desde archivos YAML/JSON en `tests/fixtures/`
