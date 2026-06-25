---
name: Incident Response
description: Playbooks de respuesta a incidentes, análisis forense digital, contención, erradicación, recuperación, y lecciones aprendidas siguiendo NIST SP 800-61.
---

# Incident Response

## Descripción general

La respuesta a incidentes es el proceso estructurado para manejar violaciones de seguridad. Este skill implementa las fases de NIST SP 800-61 (Preparation, Detection & Analysis, Containment/Eradication/Recovery, Post-Incident Activity) mediante playbooks automatizados y procedimientos manuales.

## Ciclo de vida de respuesta a incidentes

```
Preparation → Detection → Triage → Containment → Eradication → Recovery → Lessons Learned
                                                                    ↓
                                                              (Continuous Monitoring)
```

## Playbooks de respuesta

### Estructura de un playbook

```yaml
playbook:
  name: Ransomware Detection and Response
  id: IR-001
  version: 2.1
  severity: critical
  last_updated: 2026-06-20

  triggers:
    - Alerta de ransomware en SIEM (regla 100200)
    - Notificación de usuario: archivos cifrados
    - Detección de extensión no reconocida en share

  conditions:
    - Host afectado en producción
    - Más de 5 archivos cifrados
    - Presencia de nota de rescate

  steps:
    - id: 1
      name: "Containment - Network Isolation"
      action: isolate_host
      target: affected_host
      timeout: 5m
      approval: automatic
      description: "Aislar host de la red para contener propagación"

    - id: 2
      name: "Forensic Snapshot"
      action: capture_forensics
      target: affected_host
      timeout: 15m
      approval: automatic
      description: "Capturar memoria RAM, disco y metadatos de procesos"

    - id: 3
      name: "Identify Patient Zero"
      action: trace_origin
      target: network_logs
      timeout: 30m
      approval: analyst
      description: "Identificar origen de infección y vector de entrada"

    - id: 4
      name: "Eradicate Malware"
      action: kill_process
      target: malicious_process
      timeout: 5m
      approval: automatic

    - id: 5
      name: "Recover Files"
      action: restore_backup
      target: affected_share
      timeout: 60m
      approval: analyst
      description: "Restaurar archivos desde backup limpio"

    - id: 6
      name: "Post-Incident Scan"
      action: scan_network
      target: entire_segment
      timeout: 30m
      approval: automatic
      description: "Escanear todo el segmento para asegurar no propagación"

  rollback:
    - Si algún paso falla, ejecutar rollback por orden inverso
    - Notificar a SOC supervisor inmediatamente

  notifications:
    - slack: "#security-incidents"
    - email: soc@company.com
    - pagerduty: "SOC Critical"
```

## Análisis Forense Digital

### Orden de volatilidad (RFC 3227)

1. **Memoria RAM** (más volátil)
   - `dd if=/dev/mem of=mem.dump bs=1M`
   - `avml mem.lime` (Linux Memory Extractor)
   - `winpmem.exe mem.raw` (Windows)

2. **Estado de red**
   - `ss -tuanp`, `netstat -anob`
   - `lsof -i`, `fuser -v`
   - Conexiones activas, puertos en escucha

3. **Procesos en ejecución**
   - `ps auxef`, `tasklist /v`
   - `pc collection` de Volatility

4. **Archivos temporales y swap**
   - `/tmp`, `/var/tmp`, `%TEMP%`
   - Pagefile.sys, swap partition

5. **Discos duros** (menos volátil)
   - `dd if=/dev/sda of=disk.dd bs=4M`
   - `guymager` para adquisición forense

6. **Logs remotos y backups**
   - Logs SIEM, firewall, proxy, DNS
   - Backups antes del incidente

### Herramientas forenses

| Herramienta | Propósito |
|------------|-----------|
| Volatility 3 | Análisis de memoria RAM |
| Autopsy / Sleuth Kit | Análisis de discos |
| Plasmo | Parsing de prefetch, amcache, shimcache |
| Hayabusa / Chainsaw | Análisis de EVTX (Windows Event Logs) |
| Velociraptor | Recolección remota de evidencias |
| Wireshark / TShark | Análisis de PCAPs |
| binwalk | Extracción de firmware/imágenes |
| yara | Escaneo de malware en evidencias |

### Timeline analysis

```python
# Construcción de timeline forense
forensic_timeline = {
    "2026-06-24 08:00:00": "Phishing email sent to user@company.com",
    "2026-06-24 08:05:00": "User clicked link in phishing email",
    "2026-06-24 08:06:30": "DLL downloaded from hxxp://evil.com/payload.dll",
    "2026-06-24 08:07:00": "Process injected into explorer.exe",
    "2026-06-24 08:15:00": "C2 beacon established (IP: 185.xxx.xxx.xxx:443)",
    "2026-06-24 08:30:00": "Credential dumping via LSASS (T1003.001)",
    "2026-06-24 09:00:00": "Lateral movement to server DC-01 (T1021.002)",
    "2026-06-24 09:15:00": "Ransomware binary deployed and executed (T1486)"
}
```

## Contención

### Estrategias de contención

| Tipo | Método | Tiempo | Efectividad |
|------|--------|--------|-------------|
| Aislamiento de host | VLAN hopping, network quarantine | < 1 min | Alta |
| Bloqueo de IP | iptables, cloud WAF, NGFW | < 30s | Media |
| Killing de proceso | taskkill, kill, systemctl stop | < 10s | Alta |
| Revocación de tokens | AWS IAM, Azure AD, K8s | < 1 min | Alta |
| Desmontaje de share | umount, net share | < 5s | Media |

### Contención automatizada

```python
def isolate_host(host_id, reason):
    """Aísla un host de la red de producción"""
    # Cloud (AWS)
    ec2.modify_network_interface_attribute(
        NetworkInterfaceId=host_id,
        Groups=['sg-quarantine']
    )
    # On-premise (iptables)
    run_command(host_id, "iptables -A INPUT -j DROP")
    run_command(host_id, "iptables -A OUTPUT -j DROP")
    # Audit
    audit_log("ISOLATION", f"Host {host_id} isolated: {reason}")
```

## Erradicación y recuperación

### Erradicación

1. **Remoción de malware**: Desinfección con herramientas actualizadas
2. **Parcheo de vulnerabilidad explotada**: Aplicar parche crítico
3. **Rotación de credenciales**: Cambiar todas las contraseñas afectadas
4. **Revocación de certificados**: Certificados posiblemente comprometidos
5. **Reconstrucción de sistemas**: Para compromisos profundos, rebuild desde imagen limpia

### Recuperación

```bash
# Restaurar desde backup
restic restore latest --target /restore --path /data
# Verificar integridad
sha256sum /restore/data/important.db > checksum.verified
# Validar contra línea base de seguridad
oscap xccdf eval --profile cis_level2 /restore
```

## Lecciones aprendidas

### Template
```markdown
# Lessons Learned: IR-2026-042 (Ransomware)

## Resumen
- **Fecha**: 24 Junio 2026
- **Duración**: 4h 30m
- **Impacto**: 12 servidores cifrados, 3TB datos
- **Tipo**: Ransomware (LockBit 4.0 variante)

## Timeline
[Tabla con eventos clave del incidente]

## ¿Qué funcionó bien?
- Detección temprana por regla Sigma de comportamiento anómalo
- Playbook automático de contención en < 2 minutos
- Backups inmutables permitieron recuperación completa

## ¿Qué funcionó mal?
- Triage inicial tomó 25 min (objetivo: 10 min)
- Comunicación a stakeholders fue tardía
- Documentación de procedimiento post-incidente incompleta

## Causa raíz
Phishing dirigido con payload que evadió AV mediante AMSI bypass

## Recomendaciones
1. Implementar AMSI bypass detection (regla Sigma, prioridad: alta)
2. Mejorar entrenamiento anti-phishing con simulaciones (prioridad: media)
3. Revisar SLA de notificación a stakeholders (prioridad: alta)
4. Automatizar recolección forense inicial (prioridad: media)

## Plan de implementación
| Acción | Dueño | Deadline |
|--------|-------|----------|
| Regla Sigma AMSI bypass | Dev | 30 Jun 2026 |
| Simulación phishing | Security Awareness | 15 Jul 2026 |
| Revisión SLA | SOC Manager | 7 Jul 2026 |

## Firmado por
- Incident Commander: [Nombre]
- Forensic Lead: [Nombre]
- SOC Manager: [Nombre]
```
