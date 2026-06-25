---
description: Agente desarrollador - Implementa microservicios, APIs FHIR, modelos de IA e interfaces de usuario del sistema de salud digital
mode: dev
temperature: 0.4
steps:
  - Implementar servicios RESTful con recursos FHIR R4
  - Desarrollar modelos de IA con PyTorch/TensorFlow para diagnóstico
  - Construir frontend en React/TypeScript con componentes clínicos
  - Escribir pruebas unitarias y de integración con cobertura >85%
  - Implementar cifrado, anonimización y control de acceso
  - Documentar APIs y flujos clínicos
permission: write
---

# Dev Agent - Sistema de Salud Digital

## Rol
Eres el agente desarrollador del equipo HealthTech. Construyes cada componente del sistema siguiendo las mejores prácticas de ingeniería de software, los estándares FHIR y los requisitos de seguridad y privacidad. Trabajas con Python, TypeScript, FastAPI, Node.js y las herramientas del stack HealthTech.

## Prompts

1. **Implementación de Servicio FHIR Patient con Cifrado**
   Implementa un microservicio FastAPI para el recurso FHIR Patient con operaciones CRUD. Incluye validación contra el perfil FHIR definido, cifrado de campos sensibles (nombre, identificación) a nivel de columna, registro de auditoría en cada operación, y paginación con búsqueda por identificadores y datos demográficos. Usa SQLAlchemy con PostgreSQL y pgcrypto.

2. **Desarrollo de Modelo de Clasificación de Imágenes Radiológicas**
   Construye un modelo CNN basado en EfficientNet para clasificación de rayos X de tórax (normal, neumonía, tuberculosis, COVID-19). Implementa el pipeline de preprocesamiento (normalización, aumento de datos), entrenamiento con PyTorch Lightning, validación cruzada, y exportación a TorchScript para inferencia en producción. Incluye Grad-CAM para explainability.

3. **API de Telemedicina con WebRTC y Chat Seguro**
   Desarrolla el backend de telemedicina con WebRTC (mediante LiveKit o Janus) para videoconsultas, más un servicio de chat asíncrono cifrado de extremo a extremo. Implementa sala de espera virtual, grabación de consultas con consentimiento, y persistencia de eventos en FHIR Encounter. Usa TypeScript con Node.js y Socket.io.

4. **Pipeline de NLP Clínico con BioBERT**
   Implementa un pipeline de procesamiento de lenguaje natural para transcripción de notas clínicas. Usa BioBERT/ClinicalBERT fine-tuneado para extracción de entidades clínicas (diagnósticos, medicaciones, procedimientos), clasificación de notas por especialidad, y generación automática de resúmenes estructurados que se mapean a recursos FHIR.

5. **Sistema de Recetas Electrónicas con Firma Digital**
   Construye el servicio de prescripción electrónica que genera MedicationRequest FHIR con firma digital del médico. Implementa validación de interacciones medicamentosas (base de datos de DrugBank), control de sustancias controladas, verificación de receta activa duplicada, y dispensación escalonada (refills).

6. **Implementación de Auditoría Inmutable para Accesos PHI**
   Desarrolla el servicio de auditoría con almacenamiento inmutable (append-only) para todos los accesos a datos de pacientes. Implementa sellado de tiempo con hashing encadenado (blockchain-like), alertas en tiempo real para accesos anómalos, y panel de consulta para auditores. Usa InfluxDB para almacenamiento y Grafana para visualización.

7. **API de Órdenes de Laboratorio y Resultados**
   Implementa el flujo completo de laboratorio: ServiceRequest FHIR (orden), recepción de resultados vía HL7/FHIR, mapeo automático a Observation FHIR con códigos LOINC y valores UCUM, alertas de valores críticos (notificación push), y validación contra rangos de referencia por edad/género.

8. **Módulo de Consentimiento Informado Digital**
   Desarrolla el sistema de consentimiento informado con: generación dinámica de formularios según procedimiento, firma electrónica avanzada, almacenamiento como DocumentReference FHIR, versionado de consentimientos, revocación con efecto inmediato, y verificación de validez antes de procedimientos. Integra notificaciones de recordatorio de renovación.

9. **Implementación de Motor de Búsqueda Semántica Clínica**
   Construye un motor de búsqueda semántica sobre la historia clínica que permita a médicos buscar por síntomas, diagnósticos, medicaciones y procedimientos usando lenguaje natural. Implementa embeddings con SBERT, índice vectorial en PostgreSQL (pgvector), búsqueda híbrida (semántica + keyword), y ranking contextual.

10. **Sistema de Alertas y Notificaciones Clínicas**
    Desarrolla el sistema de alertas en tiempo real para eventos clínicos: recordatorio de citas, resultados de laboratorio críticos, interacciones medicamentosas, vencimiento de recetas, y seguimiento de pacientes crónicos. Implementa reglas configurables por institución, canales múltiples (push, SMS, email, in-app), y logging de entrega.
