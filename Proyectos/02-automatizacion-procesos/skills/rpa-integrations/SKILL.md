---
name: rpa-integrations
description: Patrones de integración REST/SOAP/gRPC, conectores estandarizados, manejo de autenticación, rate limiting y circuit breaker para sistemas externos.
---

# Skill: Integraciones y Conectores RPA

## Descripción

Este skill cubre el diseño e implementación de conectores para la integración con sistemas externos en la plataforma RPA/BPM, incluyendo protocolos REST, SOAP, gRPC, bases de datos y sistemas de archivos.

## Temas Cubiertos

### 1. Arquitectura de Conectores

```
┌─────────────────────────────────────────────────────┐
│                  CONNECTOR REGISTRY                   │
├─────────────────────────────────────────────────────┤
│                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │ RESTConnector│  │ SOAPConnector│  │ gRPCConn  │  │
│  ├──────────────┤  ├──────────────┤  ├───────────┤  │
│  │ - method     │  │ - wsdl_url   │  │ - proto   │  │
│  │ - url        │  │ - operation  │  │ - stub    │  │
│  │ - headers    │  │ - soap_action│  │ - timeout │  │
│  │ - auth       │  │ - timeout    │  │           │  │
│  └──────────────┘  └──────────────┘  └───────────┘  │
│                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │  SQLConnector│  │  SFTPConnector│  │ FileConn  │  │
│  ├──────────────┤  ├──────────────┤  ├───────────┤  │
│  │ - conn_str   │  │ - host       │  │ - path    │  │
│  │ - query      │  │ - username   │  │ - pattern │  │
│  │ - params     │  │ - key/pswd   │  │ - format  │  │
│  └──────────────┘  └──────────────┘  └───────────┘  │
│                                                       │
└─────────────────────────────────────────────────────┘
```

### 2. Interfaz de Conector

```python
class BaseConnector(ABC):
    @abstractmethod
    async def connect(self, config: ConnectorConfig) -> ConnectionResult:
        """Establece conexión con el sistema externo"""
        pass

    @abstractmethod
    async def execute(self, connection: Connection, request: Request) -> Response:
        """Ejecuta una operación en el sistema externo"""
        pass

    @abstractmethod
    async def disconnect(self, connection: Connection) -> None:
        """Cierra la conexión de forma segura"""
        pass

    @abstractmethod
    async def health_check(self, config: ConnectorConfig) -> HealthStatus:
        """Verifica disponibilidad del sistema externo"""
        pass
```

### 3. Autenticación Soportada

| Tipo | Configuración | Almacenamiento |
|---|---|---|
| API Key | Header `X-API-Key: {key}` | Vault secreto |
| Basic Auth | Username + Password en Base64 | Vault secreto |
| OAuth2 Client Credentials | Client ID + Secret, token endpoint | Vault + token cache |
| OAuth2 Authorization Code | Redirect URI, code exchange | Vault + refresh token |
| JWT Bearer | Token JWT firmado | Generado con clave privada en Vault |
| Certificate | Certificado TLS mutuo | Vault PKI |
| Token Exchange | STS / SAML | Vault + federación |

### 4. Rate Limiting y Throttling

- Por conector: `max_requests_per_second`, `max_requests_per_minute`, `burst_size`
- Cola de espera interna: cuando se excede el límite, las requests se encolan con timeout
- Respuesta 429 (Too Many Requests): leer header `Retry-After` y esperar
- Estrategia de backpressure: si la cola supera el límite, rechazar con error transitorio
- Token bucket algorithm para rate limiting interno

### 5. Circuit Breaker (Resilience4j / PyBreaker)

```yaml
circuit_breaker:
  name: "crm_api"
  failure_threshold: 5           # fallos consecutivos para abrir
  success_threshold: 3           # éxitos consecutivos para cerrar
  wait_duration: 30              # segundos en estado abierto
  sliding_window_size: 10        # ventana de evaluación
  record_timeout: true           # timeouts cuentan como fallo
  fallback:
    type: cache_stale
    ttl_seconds: 300
```

### 6. Conectores Especializados

- **REST**: soporta GET, POST, PUT, PATCH, DELETE; JSON, XML, form-data
- **SOAP**: soporta WSDL dinámico, WS-Security, MTOM attachments
- **gRPC**: streaming unario, server-streaming, client-streaming, bidirectional
- **SQL**: SELECT, INSERT, UPDATE, DELETE; soporta PostgreSQL, MySQL, SQL Server, Oracle, SQLite
- **Archivos**: CSV, JSON, XML, Excel, PDF; local, SFTP, S3, Azure Blob
- **Email**: IMAP (lectura), SMTP (envío), attachments, templates HTML
- **Queue**: RabbitMQ (AMQP), Kafka, AWS SQS, Azure Service Bus

### 7. Manejo de Errores Específicos por Protocolo

| Protocolo | Error Transitorio | Error Permanente |
|---|---|---|
| REST | 429, 500, 502, 503, 504, timeout, connection refused | 400, 401, 403, 404, 409, 422 |
| SOAP | SOAP Faults de servidor, timeout | SOAP Faults de cliente, WSDL inválido |
| gRPC | UNAVAILABLE, DEADLINE_EXCEEDED, RESOURCE_EXHAUSTED | INVALID_ARGUMENT, NOT_FOUND, PERMISSION_DENIED |
| SQL | connection timeout, deadlock (40001), serialization failure | syntax error, constraint violation, FK error |
| SFTP | connection timeout, EOFError, auth failure (si es temporal) | file not found, permission denied, auth failure (permanente) |
