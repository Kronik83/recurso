---
name: healthcare-fhir
description: Recursos FHIR R4, operaciones REST, perfiles personalizados, extensiones, búsqueda y validación de conformidad para interoperabilidad clínica
---

# Healthcare FHIR Skill

## Visión General
Este skill cubre el uso del estándar FHIR (Fast Healthcare Interoperability Resources) R4 para la representación e intercambio de datos clínicos. Incluye la implementación de recursos, operaciones RESTful, perfiles personalizados, extensiones y estrategias de búsqueda.

## Recursos FHIR Core
- **Patient**: datos demográficos, identificadores, contacto, gestor médico
- **Practitioner / PractitionerRole**: profesionales de salud con especialidades
- **Organization**: instituciones, departamentos, servicios
- **Encounter**: episodios de atención con clasificación, participantes, período
- **Condition**: diagnósticos y problemas de salud con codificación CIE-10/SNOMED
- **Observation**: mediciones, signos vitales, resultados de laboratorio con LOINC
- **MedicationRequest / MedicationDispense**: prescripción y dispensación
- **DiagnosticReport**: informes de laboratorio e imágenes
- **Procedure**: procedimientos realizados
- **CarePlan**: plan de cuidado y seguimiento
- **DocumentReference**: documentos clínicos (consentimientos, informes)

## Operaciones FHIR REST
- CRUD estándar: `GET`, `POST`, `PUT`, `DELETE` sobre cada recurso
- Búsqueda condicional: `GET /Patient?identifier=...&birthdate=...`
- Operaciones transaccionales: `POST /` con `Bundle` tipo `batch`/`transaction`
- Operaciones específicas: `$everything`, `$docref`, `$validate`

## Perfiles y Extensiones
- Creación de StructureDefinition para perfiles locales
- Extensiones para datos no cubiertos en recursos base
- Uso de ValueSet y ConceptMap para sistemas de codificación
- Validación de recursos contra perfiles con FHIR Validator

## Mejores Prácticas
- Usar sistemas de codificación estándar (LOINC, SNOMED, ICD-10, ATC, UCUM)
- Incluir meta.profile en cada recurso indicando el perfil usado
- Versionar recursos con meta.versionId para trazabilidad
- Usar identifiers con sistemas OID y asignadores locales
- Documentar CapabilityStatement con perfiles y operaciones soportadas

## Herramientas
- HAPI FHIR (Java) / FHIRKit (Node.js) / python-fhir / fhir.resources (Python)
- FHIR Validator para pruebas de conformidad
- Forge (Synthea) para generación de datos sintéticos
- Postman con colecciones FHIR para pruebas de integración
