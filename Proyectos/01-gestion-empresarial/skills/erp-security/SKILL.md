---
name: erp-security
description: Implementación de seguridad en sistemas ERP: RBAC, auditoría de datos sensibles, segregación de funciones, cifrado y cumplimiento normativo.
---

# Skill: Seguridad en Sistemas ERP

## Descripción

Este skill cubre la implementación de seguridad en el sistema ERP/CRM, incluyendo control de acceso basado en roles, registro de auditoría, segregación de funciones, cifrado de datos sensibles y cumplimiento con regulaciones fiscales y de protección de datos.

## Temas Cubiertos

### 1. RBAC (Role-Based Access Control)

- Jerarquía de roles con herencia de permisos: ADMIN > GERENTE > SUPERVISOR > OPERADOR > CONSULTA
- Tabla de permisos: `seg_permiso` (id, codigo, nombre, descripcion, modulo)
- Tabla de roles: `seg_rol` (id, nombre, jerarquia, es_sistema)
- Tabla de asignación: `seg_usuario_rol` (usuario_id, rol_id, modulo_id, asignado_por)
- Cache de permisos en Redis con invalidación por evento
- Anotaciones/decoradores: `@RequiresRole`, `@RequiresPermission`, `@RequiresModuleAccess`

### 2. Segregación de Funciones (SoD)

- Reglas de SoD configurables: `seg_regla_sod` (id, codigo, descripcion, activa)
- Pares de transgresión: `seg_sod_conflicto` (permiso_a_id, permiso_b_id, nivel_conflicto)
- Validación en asignación de roles: no permitir asignar roles en conflicto al mismo usuario
- Verificación en tiempo de ejecución: denegar operaciones que combinen funciones prohibidas
- Reporte de violaciones de SoD para auditoría interna

### 3. Auditoría de Datos Sensibles

- Tabla de auditoría genérica: `aud_log` (id, schema, tabla, operacion, id_registro, usuario_id, direccion_ip, User-Agent, valor_anterior JSONB, valor_nuevo JSONB, timestamp)
- Triggers automáticos en tablas sensibles (configurado vía tabla `aud_config_tabla`)
- Campos marcados como sensibles vía anotación `@Auditable` o columna `es_sensible` en diccionario
- Logs inmutables: la tabla de auditoría solo permite INSERT (trigger bloquea UPDATE/DELETE)
- Retención configurable por tipo de dato (fiscal: 10 años, laboral: 5 años, operativo: 2 años)

### 4. Cifrado de Datos

- Cifrado a nivel de columna con pgcrypto (PostgreSQL) para: datos bancarios, RFC, salarios, precios de costo
- Cifrado en tránsito: TLS 1.3 en todas las comunicaciones
- Cifrado en reposo: cifrado de disco a nivel de sistema operativo
- Gestión de llaves: HashiCorp Vault o AWS KMS con rotación automática
- Enmascaramiento de datos: políticas de masking para roles CONSULTA (ej. RFC parcial: `XXXXXX0000X`)

### 5. Autenticación y Sesiones

- JWT con access token (15 min) y refresh token (7 días) rotativo
- MFA opcional para roles administrativos (TOTP vía Google Authenticator)
- Política de contraseñas: mínimo 12 caracteres, mayúsculas, minúsculas, números, especiales
- Bloqueo de cuenta tras 5 intentos fallidos con desbloqueo programado o por administrador
- Sesiones concurrentes: máximo 3 sesiones por usuario (configurable por rol)

### 6. Cumplimiento Normativo

- Registro de operaciones para CFDIs (retención: 10 años)
- Contabilidad electrónica: generación de pólizas en formato XML SAT
- Protección de datos personales: consentimiento, portabilidad, cancelación (ARCO)
- Logs de acceso a datos sensibles para cumplimiento SOX
- Políticas de exportación de datos: solo roles autorizados, con registro y justificación
