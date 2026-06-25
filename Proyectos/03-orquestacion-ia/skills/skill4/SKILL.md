---
name: prompt-engineering
description: Técnicas de prompting, structured output, guardrails, optimización de prompts y evaluación
---

# Skill: Ingeniería de Prompts

## Visión General

Esta skill cubre las técnicas avanzadas de ingeniería de prompts para sistemas multi-agente: diseño de system prompts, structured output, few-shot prompting, chain-of-thought, guardrails de seguridad y evaluación sistemática de prompts.

## Contenido

### 1. Anatomía de un System Prompt

Estructura recomendada para system prompts de agentes:

```
# Rol
[Descripción concisa del rol y responsabilidades]

# Reglas
[Reglas de comportamiento, restricciones y límites]

# Formato de Output
[Especificación del formato de respuesta esperado]

# Herramientas Disponibles
[Lista de herramientas con descripciones]

# Ejemplos
[1-3 few-shot examples representativos]

# Notas
[Instrucciones adicionales, edge cases]
```

### 2. Structured Output con Pydantic

Forzar outputs estructurados usando schemas Pydantic. Técnicas para mejorar la adherencia al schema:

- Proporcionar el schema JSON en el prompt.
- Incluir ejemplos de outputs válidos e inválidos.
- Usar "chain-of-thought" antes de generar el structured output (pensar primero, luego estructurar).
- Implementar validación post-hoc con self-correction.

### 3. Chain-of-Thought y Variantes

Técnicas de razonamiento:

- **CoT estándar**: "Let's think step by step."
- **Self-Consistency**: Generar múltiples CoTs y votar la respuesta más común.
- **Tree-of-Thoughts**: Explorar múltiples líneas de razonamiento en paralelo con poda.
- **ReAct**: Intercalar razonamiento con acciones (llamadas a herramientas).
- **Plan-and-Solve**: Primero planificar, luego ejecutar.

### 4. Few-Shot y Dynamic Prompting

- Seleccionar ejemplos dinámicamente según la tarea (similaridad semántica con el query).
- Mantener ejemplos en un pool curado con metadatos (dificultad, tipo de tarea, dominio).
- Rotar ejemplos para evitar overfitting a ejemplos específicos.

### 5. Guardrails de Seguridad

- **Input guardrails**: Detectar y bloquear prompt injection, jailbreak attempts, contenido prohibido.
- **Output guardrails**: Filtros de contenido, verificación de factualidad (grounding), detección de PII.
- Implementar usando `Guardrails AI` o `NeMo Guardrails` con políticas configurables.

### 6. Optimización de Prompts

- Evaluar prompts con métricas objetivas: tasa de éxito, adherencia al formato, precisión factual.
- A/B testing de variantes de prompt.
- Versionar prompts en el repositorio (prompts como código).
- Usar técnicas de "prompt tuning" con ejemplos anotados.

### 7. Evaluación de Prompts

Pipeline de evaluación:

1. **Dataset de prueba**: 100+ ejemplos representativos con ground truth.
2. **Métricas**: Exact match, F1, BLEU, ROUGE, BERTScore, evaluación LLM-as-judge.
3. **Pruebas de regresión**: Cada cambio de prompt debe pasar el dataset de prueba completo.
4. **Monitoreo en producción**: Tracking de métricas por versión de prompt.
