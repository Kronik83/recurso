# Design Document — Sistema de Ciberseguridad

## Visión del sistema

Plataforma integral de seguridad informática que unifica detección de intrusiones, análisis de vulnerabilidades, respuesta a incidentes, monitoreo de red y gestión de compliance. El sistema opera en modo sensor-recolector-analizador respondedor, permitiendo despliegues on-premise, cloud híbrido y entornos Kubernetes.

## Arquitectura general

```
Sensores → Recolectores → Normalizadores → Correlacionadores → Respuesta
   │           │               │                 │                 │
   ▼           ▼               ▼                 ▼                 ▼
 Captura    Agentes       Parsers ECS       Motor de          Playbooks
 de red     (Beats,      (Logstash,       Correlación         SOAR
 (Zeek,      Fluentd,     Vector,          (Wazuh/Sigma)      (TheHive/
 Suricata)   Telegraf)    CEF/Syslog)                         Cortex)
```

## Pipeline de detección

```
Evento crudo → Recolección → Parsing/Normalización → Enriquecimiento → Correlación → Alerta → Incidente → Respuesta
     │             │                │                      │                 │            │           │
  Tráfico       Colas          ECS/CEF          GeoIP, WhoIS,      Reglas         Creación   Playbook
  de red,      Kafka/         fields            Threat Intel,      Sigma,         de caso     SOAR
  logs,        RabbitMQ                         contexto           KQL
  API calls
```

### Etapas detalladas

1. **Recolección**: Agentes (Beats, fluent-bit) envían logs a Kafka; captura de tráfico con AF_PACKET o eBPF.
2. **Parsing**: Vector/Logstash parsea a ECS (Elastic Common Schema); se validan campos obligatorios y se descartan eventos malformados.
3. **Enriquecimiento**: Se agrega geolocalización, reputación de IP (OTX/AlienVault, VirusTotal), contexto de activos (CMDB) y vulnerabilidades asociadas.
4. **Correlación**: Motor de reglas (Wazuh/Sigma) evalúa ventanas de tiempo, umbrales y relaciones entre eventos; detección de patrones multi-etapa (MITRE ATT&CK).
5. **Alerta**: Generación de alerta enriquecida con score de riesgo (severidad + criticidad activo + exploitability).
6. **Incidente**: Creación automática de caso en TheHive con toda la evidencia recolectada.
7. **Respuesta**: Ejecución de playbook SOAR: bloqueo, aislamiento, snapshot, notificación.

## Modelo de datos

### Evento
```yaml
event:
  id: UUID
  timestamp: datetime
  source: string          # host, container_id, cloud_instance
  category: string        # network, process, file, auth, dns, etc.
  action: string          # allow, deny, create, delete, modify, execute
  severity: int           # 1-5
  raw: string             # mensaje original
  ecs_version: string
  tags: [string]
```

### Alerta
```yaml
alert:
  id: UUID
  rule_id: string
  rule_name: string
  mitre_id: string        # TTP según MITRE ATT&CK
  severity: int           # 1-5
  risk_score: float       # 0-100
  events: [event_id]
  assets: [asset_id]
  timestamp: datetime
  status: string          # new, acknowledged, investigating, resolved
  assigned_to: string
```

### Incidente
```yaml
incident:
  id: UUID
  title: string
  description: string
  severity: int
  status: string          # open, containment, eradication, recovery, closed
  alerts: [alert_id]
  playbook: string
  timeline: [timeline_entry]
  evidence: [artifact]
  remediation: string
  lessons_learned: string
```

### Activo
```yaml
asset:
  id: UUID
  hostname: string
  ip: string
  os: string
  cpe: string             # Common Platform Enumeration
  environment: string     # prod, staging, dev
  criticality: int        # 1-5
  owner: string
  vulnerabilities: [cve_id]
  tags: [string]
```

### Vulnerabilidad
```yaml
vulnerability:
  cve_id: string
  cvss_score: float
  severity: string        # none, low, medium, high, critical
  exploitability: float
  impact_score: float
  affected_asset: asset_id
  description: string
  remediation: string
  status: string          # open, in_progress, mitigated, accepted, closed
  source: string          # nessus, openvas, trivy, manual
  published_date: date
  detected_date: date
```

## Estrategia de respuesta

| Tipo | Descripción | Ejemplos |
|------|-------------|----------|
| Automática | Sin intervención humana. Riesgo > 90 y confianza > 0.95 | Bloqueo de IP maliciosa, killing de proceso malicioso |
| Semi-automática | Acción sugerida requiere aprobación | Aislamiento de host, revocación de certificado |
| Manual | Analista ejecuta paso a paso | Análisis forense profundo, entrevistas, erradicación compleja |

## Integración con Threat Intelligence

- Fuentes: AlienVault OTX, MISP, AbuseIPDB, FeodoTracker, CISA Known Exploited Vulns
- Formato: STIX 2.1, TAXII, MISP events
- Enriquecimiento: correlación automática de IoCs (IP, domain, hash, URL) con eventos activos
- Atribución: mapeo de TTPs a actores APT y grupos de ransomware

## Reportes de compliance y auditoría

- **OWASP ASVS**: Reporte por nivel (1, 2, 3) con evidencia de cada control
- **NIST SP 800-53**: Mapeo de controles a configuraciones y logs
- **ISO 27001**: Anexo A — evidencia de controles, registros de auditoría, políticas
- **CIS Benchmarks**: Score de cumplimiento por máquina/ contenedor/ cluster
- **SOC 2**: Reporte de controles de seguridad, disponibilidad, confidencialidad
- Reportes exportables en PDF, HTML, JSON con evidencia adjunta y línea de tiempo

## Stack tecnológico

| Componente | Tecnología |
|------------|------------|
| SIEM / Correlación | Wazuh, Elastic Security |
| ETL / Pipeline | Logstash, Vector, Kafka |
| IDS/IPS | Suricata, Zeek, Snort |
| Escaneo de vulnerabilidades | OpenVAS, Trivy, Grype, Nmap |
| SOAR | TheHive + Cortex, Shuffle |
| Hardening | OpenSCAP, kube-bench, Docker Bench |
| Threat Intel | MISP, AlienVault OTX |
| Contenedores | Docker, Kubernetes security contexts |
| Almacenamiento | Elasticsearch, PostgreSQL |
| Lenguajes | Python (automatización), Go (herramientas red), Rust (rendimiento crítico) |

## Diagrama de despliegue

```mermaid
graph TD
    A[Sensors: Suricata/Zeek/Osquery] --> B[Message Queue: Kafka]
    C[Log Agents: Filebeat/Winlogbeat] --> B
    B --> D[Logstash / Vector: Parsing & Normalization]
    D --> E[Elasticsearch: Storage & Indexing]
    E --> F[Wazuh / Elastic SIEM: Correlation]
    F --> G[Alert: TheHive Case Management]
    G --> H[SOAR: Cortex / Shuffle Playbooks]
    H --> I[Response: Firewall / Cloud API / Ansible]
    E --> J[Kibana / Grafana: Dashboards & Reports]
    K[Vulnerability Scanners: OpenVAS/Trivy] --> L[PostgreSQL: Vulnerabilities DB]
    L --> E
    M[Threat Intel: MISP/OTX] --> F
```
