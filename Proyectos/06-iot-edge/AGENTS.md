# AGENTS.md — Sistema de IoT y Edge Computing

## Reglas y Convenciones del Proyecto

### Protocolos MQTT/CoAP/HTTP para Comunicación de Dispositivos
- Usar MQTT v5 como protocolo principal por su eficiencia, QoS y soporte para sesiones persistentes. CoAP para dispositivos con recursos extremadamente limitados. HTTP/2 solo para dispositivos con capacidad de procesamiento completa.
- Definir tópicos MQTT con estructura jerárquica: `empresa/planta/zona/dispositivo/tipo_mensaje`. Ej: `acme/planta1/linea3/sensor-temp/telemetry`.
- QoS 1 como estándar para telemetría (al menos una vez). QoS 2 para comandos y actuadores (exactamente una vez). QoS 0 solo para datos prescindibles (heartbeats).
- Todo mensaje debe incluir timestamp del dispositivo en payload. Usar ISO 8601 con zona horaria.
- Implementar Last Will and Testament (LWT) para detectar dispositivos desconectados inesperadamente.

### Procesamiento en Edge vs Cloud
- Regla general: procesar en edge lo que requiere latencia < 100ms, filtrar ruido, o funciona sin conexión a cloud. Procesar en cloud lo que requiere agregación global, ML complejo, o almacenamiento histórico.
- Los dispositivos edge deben poder operar en modo degradado sin conexión a cloud, con cola local y sincronización diferida.
- Definir pipelines de procesamiento: edge filter → edge aggregate → cloud ingest → cloud analytics.
- Las reglas de negocio en edge deben ser actualizables desde cloud mediante configuración remota (OTA config).
- Los modelos de ML en edge deben ser versionados, ligeros (TFLite, ONNX) y actualizables OTA.

### Almacenamiento de Series Temporales
- Usar InfluxDB o TimescaleDB para almacenamiento de telemetría. InfluxDB para alta cardinalidad de tags, TimescaleDB para integración con datos relacionales.
- Definir retention policies claras: raw data 7 días (downsampled a 1 min), agregaciones 30 días (downsampled a 1 hora), resúmenes 1 año.
- Los measurements/tablas deben tener tags descriptivos: device_id, sensor_type, location, unit. Fields solo para valores numéricos.
- Implementar downsampling continuo con tareas programadas (InfluxDB tasks o TimescaleDB compression policies).
- Las queries analíticas deben usar ventanas de tiempo con `GROUP BY time()` y funciones de agregación estándar.

### Manejo de Dispositivos Offline y Colas de Mensajes
- Todos los dispositivos deben tener almacenamiento local (buffer circular) para al menos 24 horas de datos en caso de pérdida de conectividad.
- Implementar mecanismo de backfill: al reconectarse, el dispositivo envía datos históricos con prioridad (más recientes primero) y timestamp original.
- El edge gateway debe implementar colas persistentes (disco) para datos no enviados a cloud, con política de expiración (ej: descartar datos > 7 días).
- MQTT Persistent Session para retener mensajes no entregados cuando el dispositivo/cliente se reconecta.

### Seguridad: TLS, Autenticación de Dispositivos, Firmware Updates
- Todo el tráfico MQTT/CoAP/HTTP debe ir cifrado con TLS 1.3. Usar certificados X.509 para autenticación mutua (mTLS).
- Cada dispositivo debe tener un identity único (certificado o clave precompartida) provisionado en fábrica o durante el onboarding.
- Los firmware updates deben ir firmados con clave privada del fabricante y verificados por el dispositivo antes de instalarse.
- Implementar Secure Boot en dispositivos edge para garantizar integridad del firmware en boot.
- Rotación periódica de credenciales y revocación inmediata mediante CRL o OCSP.

### Escalabilidad Horizontal de Brokers MQTT
- Usar clustering de brokers MQTT (EMQX, Mosquitto, VerneMQ) con load balancing y descubrimiento automático de nodos.
- Implementar sharding de tópicos por planta/región para evitar cuellos de botella. Los clientes se conectan al broker más cercano.
- Para alta disponibilidad, usar active-active cluster con replicación de sesiones y mensajes retenidos.
- Monitorear métricas de broker: conexiones activas, throughput de mensajes, latencia P99, uso de memoria.

### Stack y Convenciones Técnicas
- C/Rust para firmware y edge computing crítico. Python para gateways, procesamiento y cloud. MicroPython para dispositivos limitados.
- Código C con MISRA-C 2012 para seguridad funcional en dispositivos críticos.
- Rust con `no_std` para dispositivos embebidos, usando `embedded-hal` para abstracción de hardware.
- Contenedores Docker para servicios edge y cloud. Usar imágenes multi-arch (arm64, amd64).
- Versionado semver para firmware y protocolos. Breaking changes en protocolo = major version bump.
- Testing: hardware-in-the-loop (HIL) para firmware, integration tests para gateways, chaos engineering para infraestructura.
