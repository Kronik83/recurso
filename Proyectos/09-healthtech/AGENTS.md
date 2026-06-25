---
description: Reglas y guías para el desarrollo del Sistema de Salud Digital HealthTech
mode: orchestrator
---

# AGENTS - Sistema de Salud Digital (HealthTech)

## Reglas del proyecto

### Cumplimiento Regulatorio (HIPAA, GDPR, RGPD)
- Toda funcionalidad que maneje datos de salud debe cumplir con HIPAA (EE.UU.), GDPR (Europa) y RGPD (España/LA).
- Implementar consentimiento informado explícito para cada operación sobre datos del paciente.
- Derecho al olvido: todo dato de paciente debe ser purgable bajo solicitud conforme a RGPD Art. 17.
- Notificación de brechas: implementar mecanismos para detectar y reportar violaciones de datos en ≤72h.
- Mantener un Registro de Actividades de Tratamiento (RAT) accesible para auditoría.
- Designar un Delegado de Protección de Datos (DPO) funcional en la plataforma.

### Estándar FHIR para Interoperabilidad
- Todos los intercambios de datos clínicos deben usar recursos FHIR R4 (HL7).
- Soportar operaciones CRUD RESTful sobre recursos FHIR: Patient, Observation, MedicationRequest, Encounter, DiagnosticReport, Condition.
- Implementar búsqueda mediante parámetros FHIR (`_search`, `_include`, `_revinclude`).
- Usar perfiles FHIR personalizados (StructureDefinition) para extensiones específicas del dominio.
- Validar todos los recursos contra sus perfiles FHIR antes de persistir.
- Soportar formato JSON y XML para intercambio.

### Privacidad de Datos de Salud (Cifrado, Anonimización)
- Cifrado en reposo: AES-256 para bases de datos, volúmenes y backups.
- Cifrado en tránsito: TLS 1.3 para toda comunicación entre servicios.
- Anonimización de datos para investigación: k-anonimato y l-diversidad en conjuntos de datos exportados.
- Pseudonimización: separar identificadores directos (nombre, SSN) de datos clínicos mediante tokens.
- Nunca loguear datos sensibles (diagnósticos, medicaciones, datos demográficos completos).
- Implementar clasificación automática de datos (PII, PHI, clínicos, administrativos).

### Auditoría de Accesos a Datos Sensibles
- Registrar toda operación de lectura/escritura sobre recursos de pacientes.
- Almacenar en tabla de auditoría: usuario, recurso, acción, timestamp, dirección IP, motivo.
- Las trazas de auditoría deben ser inmutables (write-once) con sellado de tiempo.
- Alertar en tiempo real sobre patrones sospechosos (accesos fuera de horario, volúmenes anómalos).
- Las tablas de auditoría deben estar en base de datos separada y cifrada.
- Retención de logs de auditoría: mínimo 3 años (HIPAA), 5 años (RGPD).

### Integración con Dispositivos Médicos
- Soportar protocolo HL7 v2.x e IoT (MQTT) para ingesta de datos de dispositivos.
- Validar formatos de datos entrantes contra perfiles de dispositivo específicos.
- Implementar buffer de datos con tolerancia a desconexiones de red.
- Cada medición de dispositivo debe incluir metadatos: dispositivo, calibración, unidad, timestamp.
- Alertar sobre valores fuera de rango clínico con prioridad configurable.
- Mantener catálogo actualizado de dispositivos compatibles con sus especificaciones.

### Modelos de IA para Diagnóstico con Validación Clínica
- Todo modelo de IA debe pasar validación clínica antes de producción.
- Mantener versión explícita de cada modelo y sus métricas de rendimiento conocidas.
- Implementar explainability (SHAP, LIME) para cada predicción generada.
- Detectar y mitigar sesgos: evaluar modelos contra subgrupos poblacionales.
- Los modelos nunca toman decisiones autónomas: siempre requieren revisión clínica humana.
- Mantener un human-in-the-loop para supervisión de recomendaciones.
- Registrar cada predicción con su nivel de confianza y características del paciente.

### Trazabilidad de Decisiones Clínicas
- Cada acción clínica (diagnóstico, receta, derivación) debe tener un audit trail completo.
- Vincular decisiones a la evidencia que las respalda: guías clínicas, estudios, resultados de laboratorio.
- Registrar quién realizó cada acción, cuándo, desde dónde y con qué autorización.
- Soportar firmas digitales para órdenes médicas y recetas electrónicas.
- Mantener versionado de toda la historia clínica del paciente.
- Las modificaciones a registros existentes deben mantener el registro original y agregar un amendment.

## Stack Tecnológico
- Python (FastAPI, Celery, SQLAlchemy) para servicios core y ML
- TypeScript (React, Node.js) para frontend y BFF
- PostgreSQL con extensión pg_crypto para datos cifrados
- FHIR R4 (HAPI FHIR / python-fhir)
- Docker + Kubernetes para orquestación
- PyTorch/TensorFlow para modelos de IA
- Redis para caché y colas de mensajería
- MinIO para almacenamiento de imágenes médicas (DICOM)
