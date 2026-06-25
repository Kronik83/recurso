---
name: iot-security
description: Provisionamiento de dispositivos, autenticación mTLS, Secure Boot, cifrado, OTA firmado, PKI, revocación y auditoría
---

# IoT Security Skill

## Descripción

Esta skill cubre la seguridad integral de sistemas IoT, desde el dispositivo físico hasta la nube. Incluye provisionamiento de identidad, autenticación mutua con mTLS, Secure Boot, cifrado extremo a extremo, actualizaciones OTA firmadas, infraestructura PKI, revocación de certificados, hardening de gateways, y monitoreo de seguridad. El objetivo es garantizar confidencialidad, integridad, autenticidad y disponibilidad en entornos con dispositivos físicamente accesibles y redes no confiables.

## Contenido

### 1. Provisionamiento de Identidad

Cada dispositivo debe tener una identidad única y verificable.

**Métodos de Provisionamiento**:

| Método | Descripción | Seguridad | Complejidad |
|--------|-------------|-----------|-------------|
| Fábrica | Certificado X.509 grabado en hardware seguro durante manufacturing | Alta | Alta (logística) |
| Onboarding Zero-Touch | Dispositivo se registra automáticamente al primer arranque usando credencial bootstrap | Alta | Media |
| Clave Pre-Compartida (PSK) | PSK única por dispositivo configurada en fábrica o vía QR | Media | Baja |
| Usuario configura | Usuario ingresa credenciales via app/web durante instalación | Baja | Baja |

**Recomendación**: Certificado X.509 con fábrica + registro zero-touch. Usar TPM (Trusted Platform Module) o SE (Secure Element) para almacenar clave privada en hardware.

### 2. Autenticación mTLS

```
Cliente (dispositivo)                    Servidor (broker/API)
         │                                       │
         │  ClientHello                           │
         │  ServerHello + Certificado servidor    │
         │  Client Certificate Request            │
         ├───────────────────────────────────────►│
         │  Certificado cliente                   │
         │  ClientKeyExchange                     │
         │  CertificateVerify                     │
         │  (ambos verifican certificados)        │
         │                                       │
         │  ←────── Conexión TLS establecida ───►│
```

- **Verificación**: El servidor valida que el certificado del cliente está firmado por la CA confiable y no está revocado.
- **ACL**: Tras autenticación, aplicar ACL basada en CN (Common Name) = device_id.
- **Renovación**: Certificados con validez limitada (1 año). Renovación automática antes de expiración.

### 3. Secure Boot

Garantiza que solo firmware legítimo se ejecuta en el dispositivo.

**Proceso**:
1. Bootloader (ROM, inmutable) verifica firma ECDSA del bootloader secundario.
2. Bootloader secundario verifica firma del firmware principal.
3. Firmware principal verifica firma de aplicaciones y configuraciones.
4. Si alguna verificación falla, el dispositivo no arranca o entra en modo recovery.

**Implementación**:
- Clave pública del fabricante grabada en one-time programmable (OTP) memory.
- Firmware firmado con clave privada offline, nunca en el dispositivo.
- Rollback protection: evitar que se instale firmware antiguo con vulnerabilidades conocidas.

### 4. Cifrado

| Capa | Protocolo | Algoritmo | Dónde |
|------|-----------|-----------|-------|
| Transporte | TLS 1.3 | AES-256-GCM, ECDHE | Red (MQTT, HTTP, CoAP/DTLS) |
| Payload | Application-level | AES-256-GCM o ChaCha20-Poly1305 | Payload MQTT/CoAP |
| Almacenamiento | Disco local | AES-256-XTS (LUKS) | Gateway, dispositivo |

**TLS 1.3**:
- Handshake 1-RTT (vs 2-RTT en TLS 1.2), 0-RTT para reconexiones.
- Soporte solo para algoritmos seguros (no RSA, no SHA-1).
- OCSP stapling para verificación de revocación sin latencia adicional.

### 5. Firmware OTA Seguro

```
[Fabricante]
  1. Compilar firmware
  2. Firmar hash con clave privada (ECDSA P-256)
  3. Empaquetar: firmware.bin + firma + metadata (versión, hash, fecha)
  4. Subir a servidor OTA (S3)
  
[Dispositivo]
  1. Descargar paquete OTA (por bloques o HTTP range)
  2. Verificar firma con clave pública almacenada en OTP
  3. Verificar versión > versión actual (anti-rollback)
  4. Escribir en partición secundaria
  5. Marcar como booteable
  6. Reset y boot desde nueva partición
  7. Reportar resultado OK/FAIL a cloud
```

### 6. Infraestructura PKI

**Componentes**:
- **Root CA**: Offline, firmar CAs intermedias. Guardada en HSM.
- **Intermediate CA**: Online, firmar certificados de dispositivos.
- **Device Certificate**: X.509 v3 con extensions: `KeyUsage=digitalSignature`, `ExtendedKeyUsage=clientAuth`.
- **Server Certificate**: Para broker MQTT y APIs.

**Gestión de Ciclo de Vida**:
- Emisión: Registrar dispositivo → generar CSR → firmar con Intermediate CA.
- Renovación: Automática 30 días antes de expiración. Dispositivo solicita nuevo CSR.
- Revocación: CRL (Certificate Revocation List) actualizada cada hora. OCSP para verificación en tiempo real.

### 7. Hardening de Gateway

- **SO**: Usar distro minimal (Alpine Linux, Yocto, Buildroot). Deshabilitar servicios innecesarios.
- **Firewall**: iptables/nftables: solo puertos MQTT (8883), CoAP (5684), SSH (solo admin).
- **Docker**: No ejecutar como root, usar read-only root filesystem, limitar recursos.
- **Auditoría**: logs de autenticación, cambios de configuración, intentos de acceso denegado.
- **Actualizaciones**: SO y paquetes actualizados automáticamente, reinicio programado.

### 8. Monitoreo de Seguridad

- **IDS/IPS**: Snort/Suricata para tráfico de red. Detectar patrones de ataque conocidos.
- **Detección de Anomalías**: Comportamiento inusual de dispositivos (frecuencia de publicación anómala, payload inusual).
- **Honeypots**: Tópicos MQTT falsos para detectar scanners.
- **SIEM**: Enviar logs de seguridad a SIEM centralizado (Wazuh, ELK).
- **Threat Intelligence**: Alimentar con feeds de IoCs (Indicators of Compromise) para IoT.

### 9. Matriz de Riesgos IoT

| Amenaza | Impacto | Probabilidad | Mitigación |
|---------|---------|-------------|------------|
| Dispositivo físico comprometido | Alto | Media | Secure boot, anti-tamper, borrado remoto |
| Intercepción de comunicaciones | Alto | Alta | TLS 1.3, cifrado payload |
| Firmware malicioso | Crítico | Baja | Firmas, OTA seguro, Secure Boot |
| DoS al broker MQTT | Alto | Media | Rate limiting, clustering, WAF |
| Replay attack | Medio | Alta | Timestamps + seq numbers en payload |
| Side-channel (timing, power) | Medio | Baja | Implementación constante-time en crypto |
