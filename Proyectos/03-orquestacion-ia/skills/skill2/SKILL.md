---
name: agent-design
description: Patrones de diseño de agentes, tool-use, memoria, planificación y ejecución autónoma
---

# Skill: Diseño de Agentes

## Visión General

Esta skill cubre los patrones fundamentales para diseñar agentes de IA autónomos: ciclo de razonamiento, uso de herramientas, gestión de memoria, planificación y ejecución. Es la base para construir agentes confiables y extensibles.

## Contenido

### 1. Ciclo de Razonamiento del Agente

Implementar el ciclo ReAct (Reasoning + Acting) con memoria:

```python
class Agent:
    async def run(self, task: str) -> AgentResult:
        while self.should_continue():
            thought = await self.think(context)
            action = self.decide_action(thought)
            if action.type == "final_answer":
                return action.result
            observation = await self.execute_tool(action)
            context.add(thought, action, observation)
```

### 2. Tool Registry y Tool-Use

Diseñar un registro centralizado de herramientas con definición de esquemas, permisos y rate limits:

```python
class ToolRegistry:
    def register_tool(self, tool: BaseTool): ...
    def get_tool(self, name: str) -> BaseTool: ...
    async def execute_tool(self, name: str, params: dict, agent_id: str) -> ToolResult: ...

class BaseTool(ABC):
    name: str
    description: str
    parameters: type[BaseModel]
    required_permissions: list[str]
    rate_limit: int
```

### 3. Gestión de Memoria

Implementar memoria de corto plazo (sliding window), largo plazo (vector store) y episódica (summarization periódico):

```python
class MemoryManager:
    short_term: Deque[Message]  # sliding window
    long_term: VectorStore      # embeddings + retrieval
    episodic: SummaryStore      # resúmenes periódicos
```

### 4. Planificación

Patrones de planificación: Tree-of-Thoughts, ReAct, Plan-and-Solve, Chain-of-Thought. Implementar planner que descompone en subtareas con dependencias.

### 5. Reflexión y Autocrítica

Implementar ciclo de reflexión: ejecutar → observar resultado → evaluar contra expectativas → ajustar estrategia. Almacenar lecciones aprendidas en memoria episódica.

### 6. Coordinación Multi-Agente

Patrones de comunicación entre agentes: mensajería directa, bus de eventos, blackboard compartido. Implementar protocolo de acuerdos y resolución de conflictos.

### 7. Evaluación de Agentes

Métricas para evaluar agentes: tasa de éxito, eficiencia de pasos, calidad de outputs, adherencia a restricciones. Benchmarks estandarizados para comparar configuraciones.
