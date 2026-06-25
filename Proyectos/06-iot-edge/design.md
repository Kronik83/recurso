# Design Document — Sistema de IoT y Edge Computing

## Visión del Sistema IoT

Plataforma integral de Internet de las Cosas para conectar dispositivos heterogéneos (sensores, actuadores, controladores), recolectar telemetría en tiempo real, procesar datos en el edge para baja latencia, almacenar series temporales en cloud para análisis histórico, y disparar acciones automatizadas basadas en reglas de negocio y modelos predictivos.

### Principios de Diseño
1. **Offline-First**: El sistema debe funcionar con conectividad intermitente sin perder datos ni funcionalidad crítica.
2. **Seguridad por Diseño**: Autenticación mutua, cifrado extremo a extremo, firmware firmado, secure boot.
3. **Escalabilidad Elástica**: Desde 10 dispositivos en una planta hasta 1M+ dispositivos globales.
4. **Interoperabilidad**: Soporte para múltiples protocolos (MQTT, CoAP, HTTP) y formatos de datos (JSON, CBOR, Protobuf).

---

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CAPA DE APLICACIÓN (CLOUD)                     │
│  Dashboard IoT  │  APIs REST/GraphQL  │  ML Analytics  │  Alarms    │
│  Rules Engine   │  Device Manager     │  Data Lake     │  Reports   │
└────────────────────────┬────────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────────┐
│                   CAPA DE INGESTA (CLOUD EDGE)                      │
│  MQTT Broker Cluster  │  Kafka/Event Hub  │  Stream Processor       │
│  (EMQX/Mosquitto)     │  (Message Buffer) │  (Kafka Streams/Flink)  │
│  TLS Termination      │  Protocol Bridge  │  - Dedup                │
│  Authentication       │  (MQTT→Kafka)     │  - Validation           │
│  Rate Limiting        │                   │  - Downsampling         │
└────────────────────────┬────────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────────┐
│               CAPA DE TRANSPORTE Y COMUNICACIÓN                     │
│  Internet / 4G/5G / LoRaWAN / Wi-Fi / Ethernet                      │
│  Protocolos: MQTT (QoS 0,1,2) · CoAP · HTTP/2 · OPC-UA              │
└────────────────────────┬────────────────────────────────────────────┘
                         │
┌────────────────────────▼──────────────────────────────────────────────┐
│                   CAPA DE EDGE GATEWAY                                │
│  Procesamiento local │ Buffer/Store-and-Forward   │ Protocol Adapter  │
│  - Filtrado          │ - Cola persistente (disco) │ - MQTT→Modbus     │
│  - Agregación        │ - Compresión               │ - CoAP→MQTT       │
│  - Reglas locales    │ - Backfill on reconnect    │                   │
│  - ML inferencia     │                            │                   │
└────────────────────────┬──────────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────────────┐
│                   CAPA DE DISPOSITIVOS                              │
│  Sensores (temp, humedad, presión, vibración, corriente)            │
│  Actuadores (válvulas, relays, motores, alarmas)                    │
│  Controladores (PLC, RTU, ESP32, Arduino, Raspberry Pi)             │
│  Protocolos de campo: Modbus RTU/TCP, CAN bus, I2C, SPI, 1-Wire     │
└─────────────────────────────────────────────────────────────────────┘
```

### Descripción de Capas

| Capa | Hardware | Software | Conectividad |
|------|----------|----------|-------------|
| Dispositivos | ESP32, Arduino, PLC, sensores industriales | Firmware C/Rust, MicroPython | LoRaWAN, Zigbee, BLE, RS-485 |
| Edge Gateway | Raspberry Pi, Jetson Nano, industrial PC | Rust/Python, Docker, Mosquitto local | 4G/5G, Ethernet, Wi-Fi |
| Ingesta Cloud | Servidores / K8s | EMQX Cluster, Kafka, Flink | Internet (TLS 1.3) |
| Aplicación Cloud | Servidores / K8s | Node.js/Python, TimescaleDB, Grafana | APIs REST/GraphQL |

---

## Protocolos de Comunicación y Formatos de Datos

### Selección de Protocolo por Tipo de Dispositivo

| Tipo Dispositivo | Protocolo Recomendado | QoS | Payload |
|-----------------|----------------------|-----|---------|
| Sensor con batería | CoAP (UDP) | N/A (ACK) | CBOR comprimido |
| Sensor alimentado | MQTT | QoS 1 | JSON o Protobuf |
| Actuador/Controlador | MQTT | QoS 2 | JSON con confirmación |
| Dispositivo móvil | HTTP/2 (REST) | N/A | JSON |
| PLC industrial | OPC-UA / Modbus TCP | N/A | Binario |

### Estructura de Tópicos MQTT

```
acme/fabrica1/zona-a/sensor-temp-01/telemetry
acme/fabrica1/zona-a/sensor-temp-01/status
acme/fabrica1/zona-a/sensor-temp-01/config
acme/fabrica1/zona-a/actuador-valvula-01/command
acme/fabrica1/zona-a/actuador-valvula-01/response
acme/fabrica1/alerts
acme/telemetry/all                  # Wildcard para suscripción global
```

### Formato de Payload (Telemetría)

```json
{
  "device_id": "sensor-temp-01",
  "timestamp": "2026-06-25T14:30:00Z",
  "seq": 104283,
  "values": {
    "temperature": 23.45,
    "humidity": 68.2,
    "pressure": 1013.25
  },
  "status": {
    "battery": 82,
    "rssi": -67,
    "uptime": 3600040
  }
}
```

Para dispositivos limitados, usar CBOR (binary JSON) que reduce payload ~60%.

---

## Modelo de Datos

### Dispositivos (TimescaleDB/PostgreSQL)

```sql
CREATE TABLE devices (
    device_id      VARCHAR(100) PRIMARY KEY,
    type           VARCHAR(50) NOT NULL,     -- sensor, actuator, controller
    model          VARCHAR(100),
    firmware_ver   VARCHAR(20),
    location       JSONB,                     -- {plant, zone, lat, lng}
    metadata       JSONB,                     -- capacidades, configuraciones
    status         VARCHAR(20) DEFAULT 'active',
    registered_at  TIMESTAMPTZ DEFAULT NOW(),
    last_seen      TIMESTAMPTZ
);

CREATE INDEX idx_devices_type ON devices(type);
CREATE INDEX idx_devices_location ON devices USING GIN(location);
```

### Telemetría (InfluxDB / Hypertable TimescaleDB)

| Tag/Column | Tipo | Descripción |
|-----------|------|-------------|
| device_id | Tag | ID del dispositivo |
| sensor_type | Tag | Tipo de sensor (temperatura, vibración, etc.) |
| unit | Tag | Unidad de medida (°C, %, bar) |
| location | Tag | Ubicación (planta/zona) |
| time | Timestamp | Tiempo del evento (UTC) |
| value | Field | Valor numérico |
| quality | Field | Indicador de calidad (0-100) |

### Eventos y Alarmas

```sql
CREATE TABLE events (
    event_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id      VARCHAR(100) REFERENCES devices(device_id),
    event_type     VARCHAR(50) NOT NULL,     -- alert, warning, critical, info
    rule_id        VARCHAR(50),               -- qué regla disparó el evento
    severity       INTEGER DEFAULT 0,         -- 0-5 (5 = más crítico)
    message        TEXT,
    context        JSONB,                     -- valores en el momento del evento
    created_at     TIMESTAMPTZ DEFAULT NOW(),
    acknowledged   BOOLEAN DEFAULT FALSE,
    resolved_at    TIMESTAMPTZ
);

CREATE INDEX idx_events_device ON events(device_id, created_at DESC);
CREATE INDEX idx_events_severity ON events(severity, created_at DESC);
```

### Comandos

```sql
CREATE TABLE commands (
    command_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id      VARCHAR(100) REFERENCES devices(device_id),
    command_type   VARCHAR(50) NOT NULL,     -- set_value, calibrate, reboot, update_firmware
    payload        JSONB,
    status         VARCHAR(20) DEFAULT 'pending',  -- pending, sent, delivered, executed, failed, timeout
    source         VARCHAR(50),               -- user, automation, schedule
    created_at     TIMESTAMPTZ DEFAULT NOW(),
    sent_at        TIMESTAMPTZ,
    executed_at    TIMESTAMPTZ,
    response       JSONB
);
```

---

## Estrategia de Procesamiento Edge

### Filtrado Local (Edge)
- Descartar lecturas redundantes (valor no cambió significativamente desde la última lectura).
- Umbral de cambio mínimo: temperatura ±0.5°C, humedad ±2%, presión ±0.5 hPa.
- Anti-rebote: confirmar una lectura anómala con 3 muestras consecutivas antes de reportar alerta.

### Agregación Edge
- Calcular media, min, max, stddev en ventanas de 1 minuto en el gateway.
- Enviar solo agregaciones a cloud, con frecuencia configurable.
- Almacenar raw data localmente en buffer circular (últimas 24h).

### Reglas Locales (Ejecutadas en Edge)
```
IF temperatura > 85°C AND trend(temperatura, 60s) > 5°C/min
THEN send_alert("critical_overheat", device_id)
AND publish("acme/actuadores/ventilador-01/command", {state: "ON"})
```

### ML en Edge
- Modelos TFLite para detección de anomalías en vibraciones.
- Modelos ONNX para clasificación de patrones de consumo energético.
- Retraining en cloud, deployment OTA del modelo cuantizado a edge.

---

## Manejo de Conectividad Intermitente

### Estrategia Offline-First
1. **Dispositivo → Edge Gateway**: Buffer local en RAM/flash circular. Capacidad 24h a frecuencia normal.
2. **Edge Gateway → Cloud**: Cola persistente en disco (SQLite/RocksDB) con priorización de mensajes.
3. **Sincronización**: Al reconectar, enviar primero datos críticos (alertas), luego telemetría reciente, luego histórico. Usar timestamps originales.
4. **Compresión**: Usar zstd para batches de datos históricos. Ratio de compresión típico: 5x-10x.
5. **Deduplicación**: Cloud deduplica por `(device_id, seq)` para manejar reenvíos.

### QoS y Persistencia
- MQTT Clean Session = false para retener suscripciones y mensajes no entregados.
- Mensajes retenidos en brokers para que nuevos dispositivos reciban configuración al conectarse.
- Colas de mensajes con persistencia a disco en edge gateway.

---

## Seguridad

### Provisionamiento de Dispositivos
- **Fábrica**: Cada dispositivo recibe un certificado X.509 único y una clave privada durante el manufacturing.
- **Onboarding**: Al primer encendido, el dispositivo se registra con el cloud usando mTLS. El cloud verifica el certificado contra la CA.
- **Zero-Touch**: Para despliegues masivos, usar protocolo EST (Enrollment over Secure Transport) para solicitar certificado automáticamente.

### Autenticación y Autorización
- **mTLS**: Cliente y servidor se autentican mutuamente con certificados X.509.
- **ACL por Tópico**: Cada dispositivo solo puede publicar/suscribirse a tópicos que coinciden con su device_id.
- **Tokens JWT**: Para APIs REST, con claims de device_id, rol, y expiración.

### Protección de Firmware
- **Secure Boot**: El bootloader verifica la firma del firmware antes de ejecutarlo.
- **Firmware Firmado**: Cada release de firmware va firmado con clave ECDSA P-256.
- **Rollback Seguro**: Posibilidad de revertir a versión anterior si la nueva falla.
- **OTA**: Actualización por lotes (canary → 10% → 50% → 100%) con monitoreo de fallos.

### Cifrado
- **En Tránsito**: TLS 1.3 para todo el tráfico de red. OCSP stapling para verificación de certificados.
- **En Reposo**: Cifrado AES-256 en almacenamiento local de dispositivos y gateways.
- **Payload**: Opcionalmente cifrar payloads a nivel de aplicación con AES-GCM para datos sensibles.

---

## Stack Tecnológico Detallado

| Componente | Tecnología | Justificación |
|-----------|-----------|---------------|
| Firmware (dispositivos) | C (ESP-IDF) / Rust (embedded-hal) | Rendimiento, control de hardware |
| Edge Gateway | Rust / Python | Rust para crítico, Python para flexibilidad |
| Broker MQTT | EMQX Cluster | Escalable, clustering nativo, plugin de autenticación |
| Message Buffer | Kafka / Redpanda | Durabilidad, replay, alta throughput |
| Stream Processing | Kafka Streams / Flink | Ventanas de tiempo, joins, dedup |
| Time Series DB | InfluxDB (agregaciones) + TimescaleDB (relacional) | Dos cargas de trabajo diferentes |
| Reglas de Negocio | Node-RED / Custom Rules Engine | Visual para reglas simples, código para complejas |
| Dashboard | Grafana | Estándar para IoT, paneles en tiempo real |
| Device Management | Custom (Go) + OTA (AWS IoT / Azure IoT) | Provisionamiento, monitoreo, updates |
| Infraestructura Edge | Docker compose / K3s Ligero | Portabilidad, orquestación ligera |
| Identidad | AWS IoT Core / Azure DPS / Hashicorp Vault | CA, registro, rotación de certificados |
