---
name: erp-modules
description: Patrones de diseño de módulos ERP, integración entre módulos, comunicación síncrona/asíncrona, manejo de dependencias y evolución modular.
---

# Skill: Diseño de Módulos ERP

## Descripción

Este skill proporciona los patrones y mejores prácticas para el diseño, implementación e integración de módulos en el sistema ERP/CRM. Cubre desde la estructura interna de cada módulo hasta la comunicación entre módulos y la evolución independiente de cada uno.

## Temas Cubiertos

### 1. Estructura de Módulo (Spring Boot)

```
modulo/
├── config/
│   └── ModuloConfig.java
├── controller/
│   ├── EntidadController.java
│   └── dto/
│       ├── EntidadRequest.java
│       └── EntidadResponse.java
├── service/
│   ├── EntidadService.java
│   └── impl/
│       └── EntidadServiceImpl.java
├── repository/
│   └── EntidadRepository.java
├── model/
│   ├── Entidad.java
│   └── enums/
│       └── EstadoEntidad.java
├── mapper/
│   └── EntidadMapper.java
├── event/
│   ├── publisher/
│   │   └── EntidadEventPublisher.java
│   └── listener/
│       └── EntidadEventListener.java
├── exception/
│   └── EntidadNotFoundException.java
├── validation/
│   └── EntidadValidator.java
└── specification/
    └── EntidadSpecification.java
```

### 2. Comunicación entre Módulos

- **Síncrona (API interna)**: Uso de `FeignClient` en Spring o `requests` en Python para llamadas REST entre módulos. Usar circuit breaker (Resilience4j) para evitar fallos en cascada.
- **Asíncrona (Eventos)**: Publicar eventos en RabbitMQ/kafka cuando ocurren cambios de estado que otros módulos deben conocer. Usar `outbox pattern` para garantizar entrega: guardar evento en tabla local antes de publicar.
- **Base de datos compartida**: Solo para datos maestros de solo lectura (catálogos). Usar vistas o replicación en lugar de acceso directo a tablas de otros módulos.

### 3. API Gateway y Enrutamiento

- Spring Cloud Gateway o Kong para enrutar peticiones al módulo correcto
- Prefijo de ruta: `/api/v1/{modulo}`
- Rate limiting por módulo y por usuario
- Agregación de respuestas (API Composition) para dashboards que necesitan datos de múltiples módulos

### 4. Manejo de Dependencias entre Módulos

- Catálogos compartidos: módulo de administración publica eventos cuando cambian catálogos (productos, clientes, cuentas contables)
- Dependencias opcionales: un módulo debe funcionar aunque otro esté caído, con funcionalidad degradada
- Versionado de APIs internas: usar header `X-API-Version` para permitir evolución independiente
- Contratos de integración documentados en OpenAPI/Swagger por módulo

### 5. Transacciones Distribuidas

- **Saga Coreográfica**: Cada módulo ejecuta su transacción local y publica un evento. El siguiente módulo escucha y ejecuta. Si falla, cada módulo publica un evento de compensación.
- **Saga Orquestada**: Un orquestador central coordina la secuencia de transacciones y ejecuta compensaciones en orden inverso si algo falla.
- Para operaciones financieras: usar 2PC (two-phase commit) solo cuando sea estrictamente necesario, prefiriendo Sagas + consistencia eventual.
- Tabla de estado de saga: `seg_saga` (id, tipo, estado, paso_actual, datos JSONB, fecha_inicio, fecha_fin)

### 6. Evolución Independiente de Módulos

- Branch por módulo en Git: `modulo/{nombre}/*` con merge a `develop` controlado
- Pipelines de CI/CD independientes por módulo (Jenkins multibranch)
- Despliegue independiente: cada módulo es un microservicio desplegable por separado (Docker + Kubernetes)
- Feature flags para activar/desactivar funcionalidades por módulo sin redeploy
- Versionado semántico por módulo para tracking de dependencias
