# AGENTS.md — Sistema de Ciberseguridad

## Reglas y directrices para agentes de IA

### Análisis de tráfico de red y detección de anomalías
- Todo análisis debe incluir captura de paquetes (PCAP), extracción de metadatos (flows, protocolos, puertos, IPs) y detección de firmas conocidas y anomalías estadísticas.
- Implementar modelos de baseline de tráfico para detectar desviaciones (ML estadístico).
- Usar reglas Suricata/Snort para IDS/IPS y exportar alertas a formato EVE JSON.
- Los agentes deben documentar falsos positivos y ajustar umbrales dinámicamente.

### Escaneo de vulnerabilidades y gestión de CVEs
- Automatizar escaneos con Nmap, OpenVAS, Nessus y Trivy (contenedores).
- Correlacionar CVEs con activos usando CPE y priorizar por CVSS v3, exploitability y criticidad del activo.
- Mantener un SBOM (Software Bill of Materials) actualizado para cada imagen/artifact.
- Generar reportes de remediación con parches, workarounds y reglas de WAF/IPS.

### Correlación de eventos y alertas (SIEM)
- Pipeline ETL: recolección → parsing → normalización (ECS/CEF) → enriquecimiento → correlación.
- Reglas de correlación en sigma y KQL; disparar alertas de prioridad 1-5.
- Integrar fuentes: syslog, Windows Event Log, auditd, CloudTrail, k8s audit, firewall logs.
- Implementar dashboards en tiempo real para SOC con métricas de detección y latency.

### Respuesta automatizada a incidentes (SOAR)
- Playbooks en YAML/JSON con triggers, condiciones, acciones y aprobaciones.
- Acciones: bloqueo de IP (iptables/cloud API), aislamiento de host, killing de procesos, revocación de tokens, snapshot forense.
- Integración con TheHive/Cortex para case management y análisis automático.
- Escalado semi-automático: incidentes críticos requieren aprobación humana.

### Hardening de sistemas y contenedores
- Aplicar benchmarks CIS para Linux, Windows, Docker, Kubernetes y cloud (AWS/GCP/Azure).
- Escanear imágenes con Docker Scout, Trivy, Grype; rechazar imágenes con CVEs críticos.
- Configurar Seccomp, AppArmor/SELinux, rootless containers, read-only filesystems.
- Auditoría continua con OpenSCAP y kube-bench; generar reportes de compliance.

### Compliance: OWASP, NIST, ISO 27001
- Mapear controles técnicos a marcos: OWASP ASVS (niveles 1-3), NIST SP 800-53, ISO 27001 Anexo A.
- Generar evidencia automatizada: logs, capturas, configuraciones, reports de escaneo.
- Cada release debe incluir un análisis de impacto de seguridad (security impact assessment).
- Mantener un registro de riesgos y tratamiento en el repositorio.

### Manejo seguro de credenciales y secrets
- Prohibir hardcoding de secrets; usar Vault, AWS Secrets Manager, o SOPS cifrado con age/GPG.
- Rotación automática de claves, certificados y tokens; auditoría de acceso a secrets.
- Escanear repositorios en busca de secrets expuestos (git secrets, truffleHog, Gitleaks).
- Las pipelines CI/CD deben fallar si se detectan secrets en el código.

### Convenciones de código y documentación
- Python: type hints, bandit para SAST, safety para dependencias, pytest para unit tests.
- Go: govulncheck, gosec, staticcheck, testing nativos, benchmarks de rendimiento.
- Rust: cargo audit, clippy, rustsec, fuzzing con cargo-fuzz.
- Toda regla de detección debe incluir: metadata, descripción, severidad, tags MITRE ATT&CK, lógica y pruebas.
- Documentar en formato markdown con diagramas Mermaid; mantener un CHANGELOG por release.
