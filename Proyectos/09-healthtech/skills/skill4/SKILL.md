---
name: healthcare-integration
description: Integración con sistemas de salud legacy (HL7 v2, DICOM), dispositivos médicos, laboratorios, farmacias y sistemas externos vía FHIR
---

# Healthcare Integration Skill

## Visión General
Este skill cubre la integración del sistema de salud digital con el ecosistema existente: sistemas hospitalarios legacy, dispositivos médicos, laboratorios clínicos, farmacias, servicios de imágenes y plataformas de salud pública. El objetivo es lograr interoperabilidad bidireccional manteniendo consistencia de datos y cumplimiento regulatorio.

## Integración HL7 v2.x
- **Mensajes estándar**: ADT (admisiones), ORU (resultados), ORM (órdenes), SIU (agenda), MFN (maestros)
- **Segmentos clave**: MSH, PID, PV1, OBX, OBR, DG1, RXE, RXA
- **Conexiones**: MLLP sobre TCP, LLP sobre TLS
- **Motores de integración**: Mirth Connect / HAPI FHIR para transformación HL7 → FHIR
- **Mapeo típico**: ADT^A01 → Patient + Encounter; ORU^R01 → Observation + DiagnosticReport

## Integración DICOM (Imágenes Médicas)
- **Servicios**: DICOM C-STORE (almacenar), C-FIND (buscar), C-MOVE (mover), WADO (web)
- **Modalidades**: CR (rayos X), CT (tomografía), MR (resonancia), US (ultrasonido), DX (digital)
- **Integración con PACS**: orquestación con servidor DICOM compatible (Orthanc, DCM4CHE, Conquest)
- **Visualización**: OHIF Viewer / Cornerstone.js para visualización en navegador
- **FHIR ImagingStudy**: metadatos de estudios de imagen vinculados a Patient y Encounter
- **IA sobre imágenes**: pipeline DICOM → preprocesamiento → inferencia → resultado en FHIR

## Integración con Dispositivos Médicos
- **Protocolos**: MQTT, HL7 v2, IEEE 11073 (ISO/IEEE 11073 Personal Health Data)
- **Tipos de dispositivos**: tensiómetros, glucometros, oxímetros, ECG portátil, bombas de infusión
- **Catálogo de dispositivos**: registro con tipo, fabricante, modelo, versión de firmware, calibración
- **Validación de datos**: rangos fisiológicos, formato, integridad, secuencia temporal
- **Alertas**: valores críticos, desconexión, batería baja, mal funcionamiento
- **Seguridad**: autenticación de dispositivos, cifrado extremo-a-extremo, firmware updates seguros

## Integración con Laboratorios
- **Órdenes**: HL7 ORM → FHIR ServiceRequest con código de prueba (LOINC)
- **Resultados**: HL7 ORU → FHIR DiagnosticReport + Observation (LOINC, valor, UCUM, rango referencia)
- **Catálogo de pruebas**: FHIR ActivityDefinition o recurso propio con valores de referencia por edad/género
- **Alertas críticas**: callback HL7 o webhook FHIR para resultados urgentes
- **LIS externo**: integración con sistemas de información de laboratorio vía HL7/FHIR

## Integración con Farmacias (Receta Electrónica)
- **Prescripción**: FHIR MedicationRequest → sistema de farmacia
- **Dispensación**: FHIR MedicationDispense → actualización de estado en EHR
- **Validación farmacéutica**: interacciones, alergias, dosis máximas, duplicados
- **Receta renovable**: refills controlados con autorización escalonada
- **Sustancias controladas**: trazabilidad adicional, firma digital, notificación a autoridades

## Integración con Sistemas de Salud Pública
- **Reportes epidemiológicos**: notificación obligatoria de enfermedades (ETS, tuberculosis, COVID-19)
- **Vacunaciones**: FHIR Immunization → registro poblacional
- **Mortalidad**: FHIR Observation o DocumentReference para certificados de defunción
- **Formatos**: agregación anonimizada, formatos estándar nacionales e internacionales

## Integración con Aseguradoras y Facturación
- **Elegibilidad**: FHIR CoverageEligibilityRequest / Response
- **Autorizaciones**: FHIR Claim / ClaimResponse para pre-autorización
- **Facturación**: HL7 v2.6 EDI o FHIR ExplanationOfBenefit
- **Códigos**: ICD-10 (diagnóstico), CPT/HCPCS (procedimiento), NDC (medicamento)

## Herramientas
- Mirth Connect / InterSystems Ensemble / Apache Camel para integración HL7
- Orthanc / DCM4CHE como servidores DICOM
- OHIF / Cornerstone.js para visualización de imágenes
- Mosquitto / HiveMQ para MQTT
- Kafka para streaming de eventos de integración
- API Gateways (Kong, KrakenD) para routing y transformación FHIR
