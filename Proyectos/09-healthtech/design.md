---
description: Diseño arquitectónico del Sistema de Salud Digital HealthTech
---

# Design Document - Sistema de Salud Digital

## Visión del Sistema
Plataforma integral de salud digital que centraliza historias clínicas electrónicas (EHR), telemedicina, diagnóstico asistido por IA, interoperabilidad mediante FHIR, y gestión administrativa de citas, recetas y laboratorios. El sistema busca reducir la carga administrativa del personal médico, mejorar la precisión diagnóstica con apoyo de IA, y garantizar la continuidad asistencial mediante interoperabilidad con otros sistemas de salud.

## Arquitectura General

```
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (Kong/KrakenD)               │
├──────────┬──────────┬──────────┬──────────┬─────────────────┤
│   EHR    │ Telemed  │   IA     │ Farmacia │  Laboratorio    │
│  Module  │  Module  │  Module  │  Module  │    Module       │
├──────────┴──────────┴──────────┴──────────┴─────────────────┤
│                 FHIR API Layer (R4)                         │
├─────────────────────────────────────────────────────────────┤
│          PostgreSQL (cifrado)  |  Redis  |  MinIO           │
└─────────────────────────────────────────────────────────────┘
```

### Módulo EHR (Historia Clínica Electrónica)
- CRUD de recursos FHIR Patient, Encounter, Condition, Observation
- Versionado completo de historias clínicas
- Búsqueda semántica sobre datos clínicos
- Línea de tiempo visual del paciente
- Gestión de consentimientos y directivas anticipadas

### Módulo de Telemedicina
- Videoconsulta en tiempo real (WebRTC) con grabación opcional
- Sala de espera virtual y cola de pacientes
- Chat seguro asíncrono integrado al expediente
- Recetario electrónico durante la consulta
- Integración con dispositivos de monitoreo remoto

### Módulo de IA para Diagnóstico
- Modelos de clasificación de imágenes (radiológicas, dermatológicas)
- Procesamiento de lenguaje natural para transcripción clínica
- Sistema de recomendación de diagnóstico diferencial
- Detección temprana de deterioro del paciente (Early Warning Score)
- Validación clínica con explainability (SHAP, Grad-CAM)

### Módulo de Farmacia
- Recetas electrónicas con firma digital
- Interacción medicamentosa checking
- Gestión de dispensación y control de inventario
- Integración con farmacias externas vía FHIR
- Alerta de alergias y contraindicaciones

### Módulo de Laboratorio
- Órdenes de laboratorio electrónicas
- Recepción automatizada de resultados (HL7/FHIR)
- Catálogo de pruebas con valores de referencia
- Alertas de valores críticos
- Integración con sistemas LIS externos

## Flujo de Atención Completo

```
Cita → Llegada → Triaje → Consulta → Diagnóstico → Receta → Seguimiento
```

1. **Agendamiento**: Paciente agenda cita (web/app) o recepción asigna
2. **Pre-consulta**: Cuestionario de síntomas y documentos previos
3. **Llegada**: Check-in en kiosko o recepción, actualización de datos
4. **Triaje**: Enfermería registra signos vitales → Observation FHIR
5. **Consulta**: Médico revisa historia, realiza diagnóstico, genera notas
6. **Diagnóstico**: Condition FHIR + IA sugiere diagnósticos diferenciales
7. **Plan**: MedicationRequest, Procedure, ServiceRequest FHIR
8. **Receta**: Prescripción electrónica con firma digital
9. **Laboratorio**: Órdenes de análisis y recepción de resultados
10. **Seguimiento**: Encounter de control, monitoreo remoto, recordatorios

## Modelo de Datos FHIR

### Patient
```json
{
  "resourceType": "Patient",
  "id": "uuid",
  "identifier": [{"system": "urn:oid:1.2.3.4", "value": "HIST-001"}],
  "name": [{"use": "official", "family": "Pérez", "given": ["María"]}],
  "gender": "female",
  "birthDate": "1990-05-15",
  "generalPractitioner": [{"reference": "Practitioner/dr-001"}]
}
```

### Observation (Signos Vitales, Resultados Lab)
- Código LOINC obligatorio para cada observación
- Valor con unidad UCUM estandarizada
- Referencia al Encounter y Patient
- Rango de referencia según edad/género

### MedicationRequest
- Medicamento codificado con Diccionario de Especialidades Farmacéuticas
- Dosis, frecuencia, duración, vía de administración
- DispenseRequest para control de dispensación
- Sustitución permitida (genérico) con validación

### Encounter
- Clasificación: ambulatorio, emergencia, hospitalización, telemedicina
- Participantes: médico, enfermero, paciente
- Período con start/end timestamp
- Diagnósticos asociados (Condition con role)

## Estrategia de Interoperabilidad

### FHIR REST API
- Endpoints estándar: `/Patient`, `/Observation`, `/MedicationRequest`, `/Encounter`
- Búsqueda por identificadores, fechas, códigos
- Soportar operaciones `$everything` (expediente completo), `$docref` (documento clínico)
- Capability Statement exponiendo perfiles soportados

### Integraciones Externas
- HIS legacy: mapeo HL7 v2 → FHIR mediante adaptador
- Farmacias: intercambio de MedicationRequest/MedicationDispense
- Laboratorios: recepción HL7 ORU → FHIR DiagnosticReport
- Imagenología: integración DICOM con servidor PACS
- Gobiernos: reportes epidemiológicos agregados

### API Management
- Rate limiting por institución
- OAuth2 con scopes FHIR (`patient/*.read`, `user/*.write`)
- SMART on FHIR para aplicaciones third-party
- Consentimiento por recurso y propósito de uso

## Seguridad y Privacidad

### Cifrado
- **En reposo**: AES-256-GCM en tablas PHI, pg_tde o similar
- **En tránsito**: TLS 1.3 mutual (mTLS entre microservicios)
- **Column-level encryption** para campos sensibles (diagnóstico, SSN)
- Claves gestionadas con Vault (rotación automática cada 90 días)

### Anonimización
- k-anonimato (k≥5) en datasets de investigación
- Reemplazo de identificadores directos por tokens hash
- Generalización de fechas (año-mes) y ubicaciones (ciudad)
- Ruido diferencial para consultas agregadas

### Auditoría
- Logs estructurados en formato CEF/JSON para SIEM
- Base de datos separada para auditoría (InfluxDB + Grafana)
- Alertas automáticas en accesos anómalos
- Panel de auditoría para DPO y compliance officers

## Integración de Modelos de IA

### Pipeline de Inferencia
```
Solicitud Clínica → Preprocesamiento → Modelo → Postprocesamiento → Explicación → Validación → Resultado
```

### MLflow para ciclo de vida
- Registro de experimentos con métricas de validación clínica
- Model Registry con stages: staging → clinical-validation → production
- Shadow deployment: modelo corre en paralelo sin impacto en decisiones
- A/B testing controlado con supervisión clínica

### Modelos Previstos
- **Clasificación de imágenes**: CNN (EfficientNet, ResNet) para rayos X, dermatoscopía
- **NLP clínico**: BioBERT/ClinicalBERT para extracción de entidades y resúmenes
- **Predicción de riesgo**: Gradient Boosting (XGBoost, LightGBM) para escalas de riesgo
- **Sistemas de recomendación**: Graph Neural Networks para diagnóstico diferencial
- **Detección de anomalías**: Autoencoders para valores atípicos en laboratorio

### Requisitos de Explicabilidad
- SHAP para modelos tabulares (riesgo, recomendación)
- Grad-CAM para modelos de imágenes
- LIME para NLP y modelos mixtos
- Reporte de explicación adjunto a cada predicción en FHIR (Observation.component)
