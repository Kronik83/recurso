---
name: healthcare-ai
description: Modelos de IA para diagnóstico clínico, validación clínica, explicabilidad (XAI), detección de sesgos, registro y versionado de modelos con MLflow
---

# Healthcare AI Skill

## Visión General
Este skill cubre el desarrollo, validación y despliegue de modelos de inteligencia artificial para aplicaciones clínicas. Incluye técnicas de deep learning para imágenes médicas, NLP clínico, sistemas de recomendación de diagnóstico, y los procesos rigurosos de validación clínica y explicabilidad requeridos en salud.

## Tipos de Modelos

### Visión por Computadora Clínica
- **Clasificación de imágenes**: CNN (EfficientNet, ResNeXt, DenseNet) para rayos X, TC, RM, dermatoscopía, retinografía
- **Segmentación**: U-Net, Mask R-CNN para órganos, tumores, lesiones
- **Detección de objetos**: YOLO, Faster R-CNN para nódulos, fracturas, anomalías focales
- **Arquitecturas**: 2D y 3D (para TC, RM volumétricas), transformers (ViT, Swin)

### Procesamiento de Lenguaje Natural Clínico
- **Extracción de entidades**: BioBERT, ClinicalBERT, PubMedBERT para NER de diagnósticos, medicaciones
- **Clasificación de textos**: notas de evolución, informes, epicrisis
- **Resúmenes automáticos**: Pegasus, BART fine-tuneados en dominios clínicos
- **Codificación automática**: mapeo de texto libre a CIE-10, SNOMED, LOINC

### Modelos Tabulares y Predictivos
- **Predicción de riesgo**: Gradient Boosting (XGBoost, LightGBM, CatBoost) para escalas de riesgo clínico
- **Supervivencia**: Random Survival Forests, DeepSurv para pronósticos
- **Series temporales**: LSTM, Transformers para signos vitales y predicción de deterioro
- **Detección de anomalías**: Isolation Forest, Autoencoders para resultados de laboratorio

## Validación Clínica
- **Retrospectiva**: validación con datos históricos anotados por comité clínico
- **Prospectiva**: estudio clínico controlado con pacientes reales
- **Métricas**: sensibilidad, especificidad, VPP, VPN, AUC-ROC, F1, Cohen's Kappa
- **Estratificación**: rendimiento por subgrupos (edad, género, etnia, comorbilidades)
- **Validación externa**: prueba en datasets de otras instituciones

## Explicabilidad (XAI)
- **SHAP**: valores Shapley para modelos tabulares (riesgo, recomendación)
- **Grad-CAM / Grad-CAM++**: mapas de activación para modelos de imágenes
- **LIME**: explicaciones locales para NLP y modelos mixtos
- **Counterfactuales**: "qué cambiaría la predicción"
- **Reportes de explicación**: adjuntos a cada predicción como Observation FHIR

## Detección de Sesgos
- Evaluación de sesgo demográfico: diferencias en precisión por grupo
- Sesgo de selección: distribución de datos de entrenamiento vs población objetivo
- Sesgo de etiquetado: variabilidad inter-anotador
- Mitigación: reweighting, data augmentation, entrenamiento adversarial
- Monitoreo continuo de sesgo en producción

## MLOps para Salud
- **MLflow**: registro de experimentos, versionado de modelos, stages
- **Shadow deployment**: modelo corre en paralelo sin impacto clínico
- **A/B testing**: asignación controlada de pacientes a modelo vs control
- **Monitoreo en producción**: drift de datos, drift de concepto, accuracy decay
- **Human-in-the-loop**: toda recomendación revisada por clínico antes de acción

## Herramientas
- PyTorch / TensorFlow / JAX para deep learning
- scikit-learn / XGBoost / LightGBM para modelos tabulares
- Hugging Face Transformers para NLP clínico
- MONAI para imágenes médicas
- SHAP / LIME / Captum para explicabilidad
- MLflow / Kubeflow para MLOps
