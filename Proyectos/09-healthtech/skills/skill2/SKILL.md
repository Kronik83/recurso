---
name: healthcare-compliance
description: Cumplimiento normativo HIPAA, GDPR/RGPD, auditoría de accesos, gestión de consentimientos, residencia de datos y gobierno de datos clínicos
---

# Healthcare Compliance Skill

## Visión General
Este skill cubre los aspectos regulatorios y de compliance necesarios para operar una plataforma de salud digital. Incluye cumplimiento con HIPAA (EE.UU.), GDPR (Europa) y RGPD (España/LATAM), así como mecanismos de auditoría, consentimiento y gobierno de datos.

## HIPAA (Health Insurance Portability and Accountability Act)
- **Regla de Privacidad**: control sobre uso y divulgación de PHI
- **Regla de Seguridad**: salvaguardas administrativas, físicas y técnicas
- **Regla de Notificación de Brechas**: notificación en ≤60 días (≤72h para ransomware)
- **Regla de Omnibus**: responsabilidad extendida a business associates
- **PHI (Protected Health Information)**: 18 identificadores directos

## GDPR / RGPD
- **Art. 5**: principios de tratamiento (licitud, lealtad, transparencia, minimización)
- **Art. 7**: consentimiento explícito para datos de salud
- **Art. 9**: categorías especiales de datos (salud, genética)
- **Art. 17**: derecho al olvido
- **Art. 20**: portabilidad de datos (formato estructurado)
- **Art. 22**: decisiones automatizadas (derecho a intervención humana)
- **Art. 33**: notificación de brechas en ≤72h
- **Art. 35**: Evaluación de Impacto (EIPD) para tratamientos de salud

## Auditoría de Accesos
- Registro inmutable de todas las operaciones sobre PHI
- Campos obligatorios: usuario, recurso, acción, timestamp, IP, motivo
- Alertas automáticas en patrones sospechosos (accesos fuera de horario)
- Retención: mínimo 3 años (HIPAA), 5 años (RGPD)
- Base de datos de auditoría separada y cifrada

## Gestión de Consentimientos
- Consentimiento granular por propósito (tratamiento, investigación, facturación)
- Registro de otorgamiento, modificación, revocación y expiración
- Verificación de validez antes de cada operación
- Consentimiento como recurso FHIR (Consent con provisión)

## Residencia de Datos
- Almacenamiento de datos en región geográfica del paciente
- Restricción de transferencias internacionales (GDPR Art. 44-49)
- Cláusulas contractuales estándar (SCC) para transferencias
- Certificaciones: Privacy Shield (UE-EE.UU.), adequacy decisions

## Gobierno de Datos
- Clasificación de datos: PHI, PII, clínicos, administrativos, anonimizados
- Políticas de retención y destrucción segura
- Data Protection Impact Assessment (DPIA) para nuevos procesamientos
- Designación de DPO (Data Protection Officer)
- Registro de Actividades de Tratamiento (RAT)

## Herramientas
- OneTrust / BigID para gestión de privacidad
- Vault para gestión de secretos y claves de cifrado
- Wazuh / Splunk para SIEM y detección de incidentes
- OpenSearch para búsqueda y análisis de logs de auditoría
