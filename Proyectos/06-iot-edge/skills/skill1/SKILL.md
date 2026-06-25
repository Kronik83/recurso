---
name: iot-protocols
description: MQTT, CoAP, HTTP/2, protocolos binarios, QoS, manejo de sesiones persistente, bridges y clustering de brokers
---

# IoT Protocols Skill

## Descripción

Esta skill cubre los protocolos de comunicación fundamentales para sistemas IoT. Incluye MQTT (v3.1.1 y v5), CoAP, HTTP/2, protocolos binarios (CBOR, Protobuf, MessagePack), y patrones de comunicación para dispositivos con recursos limitados. Se enfoca en la selección, configuración y optimización de protocolos para diferentes perfiles de dispositivos y requisitos de QoS.

## Contenido

### 1. MQTT — Message Queuing Telemetry Transport

Protocolo publish/subscribe sobre TCP, diseñado para dispositivos con recursos limitados y redes con latencia variable.

#### Versiones y Características

| Característica | MQTT 3.1.1 | MQTT 5 |
|----------------|------------|--------|
| Sesiones persistentes | Clean Session | Session Expiry Interval |
| Códigos de razón | Limitados | 162 códigos detallados |
| Message Expiry | No | Sí (Message Expiry Interval) |
| User Properties | No | Sí (metadata en header) |
| Flow Control | No | Receive Maximum |
| Shared Subscriptions | No | $share/{group}/{topic} |

#### Calidad de Servicio (QoS)

| QoS | Garantía | Uso Recomendado |
|-----|----------|-----------------|
| 0 | At most once | Heartbeats, datos prescindibles, telemetría no crítica |
| 1 | At least once (puede duplicar) | Telemetría estándar, actualizaciones de estado |
| 2 | Exactly once | Comandos a actuadores, datos financieros, eventos críticos |

MQTT 5 añade `Receive Maximum` para control de flujo y `Message Expiry Interval` para evitar entregar mensajes obsoletos.

#### Tópicos y Wildcards

```
acme/planta1/+/temperatura    # + wildcard: un nivel
acme/#                        # # wildcard: múltiples niveles
$SYS/broker/uptime            # Tópicos del sistema ($SYS prefijo)
```

#### Best Practices MQTT
- **Last Will Testament (LWT)**: Todo dispositivo debe definir un mensaje de último testamento para detectar caídas inesperadas.
- **Retained Messages**: Usar para estado actual (configuración, último valor conocido). Solo el último mensaje retenido por tópico.
- **Persistent Session**: Habilitar para clientes que se desconectan frecuentemente. El broker almacena suscripciones y mensajes QoS 1/2 no entregados.
- **Keep Alive**: Configurar según frecuencia de envío normal. Típico 60-300s.

### 2. CoAP — Constrained Application Protocol

Basado en UDP, diseñado para dispositivos con recursos muy limitados (microcontroladores, redes LPWAN).

- Usa DTLS para seguridad (equivalente a TLS sobre UDP).
- Métodos: GET, POST, PUT, DELETE (similar REST).
- Confirmable (CON) / Non-confirmable (NON) mensajes.
- Observación (Observe): el servidor notifica cambios al cliente (similar a suscripción).
- Descubrimiento de recursos via `/.well-known/core`.

Comparativa CoAP vs MQTT-SN:
- CoAP mejor para request/response y dispositivos con sleep prolongado.
- MQTT-SN mejor para publish/subscribe con gateway que traduce a MQTT TCP.

### 3. Protocolos Binarios para Payload

**CBOR** (Concise Binary Object Representation):
- Basado en JSON, formato binario. ~50% más pequeño que JSON.
- Soporta tipos: integers, strings, arrays, maps, bytes, floating point.
- Ideal para dispositivos con CPU limitada (parseo simple).

**Protocol Buffers** (Protobuf):
- Schema predefinido (.proto), serialización binaria.
- ~60-80% más pequeño que JSON, más rápido de parsear.
- Requiere generación de código para cada lenguaje.
- Desventaja: no human-readable, schema management necesario.

**MessagePack**:
- Similar a CBOR, compatible con JSON (puede convertir bidireccionalmente).
- Menos eficiente que CBOR pero más adoptado en algunos ecosistemas.

### 4. QoS y Manejo de Sesiones

**Estrategia de QoS según tipo de dispositivo**:
- **Sensores con batería**: QoS 0 (no esperan ACK, ahorran energía). CoAP con NON es aún más eficiente.
- **Sensores alimentados**: QoS 1. Balance entre confiabilidad y overhead.
- **Actuadores críticos**: QoS 2. Garantía de entrega exactamente una vez.
- **Configuración y comandos**: QoS 2 con respuesta de confirmación en payload.

**Persistencia de Sesión**: El broker almacena:
- Suscripciones activas del cliente.
- Mensajes QoS 1/2 no entregados.
- La sesión expira según `Session Expiry Interval` (MQTT 5) o al reconectar con Clean Session=true.

### 5. Bridges y Clustering de Brokers

**Bridge MQTT**: Conexión entre dos brokers para reenviar mensajes entre dominios.
- Útil para conectar edge gateway → cloud broker.
- Configurar tópicos locales vs remotos.
- Posibilidad de cola persistente en el bridge para tolerancia a fallos.

**Clustering**:
- EMQX, VerneMQ, HiveMQ soportan clustering nativo.
- Shared subscriptions para balanceo de carga entre consumidores.
- Descubrimiento automático de nodos via seed nodes o DNS.
- Replicación de sesiones y mensajes retenidos entre nodos.
