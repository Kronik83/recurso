# Recurso — Plantillas de Agentes y Proyectos para OpenCode

Repositorio con **126 archivos Markdown** (12,000+ líneas) de configuración para [OpenCode](https://opencode.ai), el asistente de codificación con IA.

---

## Estructura

```
recurso/
├── Agentes/                    ← 6 agentes genéricos reutilizables
└── Proyectos/                  ← 10 tipos de proyecto
    ├── 01-gestion-empresarial/
    ├── 02-automatizacion-procesos/
    ├── 03-orquestacion-ia/
    ├── 04-saas-ecommerce/
    ├── 05-analisis-datos-bi/
    ├── 06-iot-edge/
    ├── 07-ciberseguridad/
    ├── 08-gaming-simulacion/
    ├── 09-healthtech/
    └── 10-cloud-native-devops/
```

---

## Agentes Genéricos (`Agentes/`)

| Archivo | Modo | Propósito |
|---------|------|-----------|
| `orchestrator.md` | primary | Orquesta el ciclo completo: plan → design → dev → test → doc |
| `planner.md` | subagent | Analiza requerimientos y genera planes priorizados |
| `dev.md` | subagent | Desarrollador políglota — se adapta al lenguaje del proyecto |
| `designer.md` | subagent | Diseña estructuras de datos, esquemas y componentes |
| `tester.md` | subagent | Crea tests, verifica implementaciones, reporta calidad |
| `documenter.md` | subagent | Genera documentación técnica y de usuario |

Cada agente incluye **10 prompts genéricos** listos para usar.

---

## Proyectos (`Proyectos/`)

Cada proyecto contiene **12 archivos** con la siguiente estructura:

```
proyecto/
├── AGENTS.md                    ← Reglas y convenciones del proyecto
├── design.md                    ← Documento de diseño arquitectónico
├── agents/
│   ├── orchestrator.md          ← 10 prompts específicos del dominio
│   ├── planner.md               ← 10 prompts específicos del dominio
│   ├── dev.md                   ← 10 prompts específicos del dominio
│   ├── designer.md              ← 10 prompts específicos del dominio
│   ├── tester.md                ← 10 prompts específicos del dominio
│   └── documenter.md            ← 10 prompts específicos del dominio
└── skills/
    ├── skill1/SKILL.md          ← Skill especializado
    ├── skill2/SKILL.md
    ├── skill3/SKILL.md
    └── skill4/SKILL.md
```

### Proyecto 01 — Sistema de Gestión Empresarial (ERP/CRM)
**Stack:** Java/Spring Boot o Python/Django, PostgreSQL, React, REST  
**Skills:** `erp-database`, `erp-security`, `erp-modules`, `erp-reports`  
Reglas: arquitectura modular, transacciones ACID, RBAC, auditoría.

### Proyecto 02 — Automatización de Procesos (RPA/BPM)
**Stack:** Python, Node.js, Go, RabbitMQ/Kafka, Docker  
**Skills:** `rpa-pipelines`, `rpa-integrations`, `rpa-error-handling`, `rpa-scheduling`  
Reglas: pipelines DAG, idempotencia, trazabilidad, circuit breaker.

### Proyecto 03 — Orquestación de IA / Multi-Agent
**Stack:** Python, LangChain, FastAPI, Vector DBs, LLM APIs  
**Skills:** LLM integration, agent design, RAG patterns, prompt engineering  
Reglas: agentes con roles, RAG, memoria, rate limiting, structured output.

### Proyecto 04 — Plataforma SaaS / E-commerce
**Stack:** TypeScript, Next.js/React, Node.js, PostgreSQL, Redis, Stripe  
**Skills:** Multi-tenancy, payments, frontend SSR, catalog management  
Reglas: multi-tenant, auth JWT, pagos, carrito, SEO, escalabilidad.

### Proyecto 05 — Análisis de Datos y BI
**Stack:** Python, Pandas, Spark, SQL, Airflow, dbt, Power BI  
**Skills:** Data warehouse, ETL pipelines, data visualization, analytics engineering  
Reglas: ETL/ELT, modelos dimensionales, calidad de datos, orquestación.

### Proyecto 06 — IoT y Edge Computing
**Stack:** C, Rust, Python, MQTT, InfluxDB, ESP32, Edge computing  
**Skills:** IoT protocols, edge computing, time series, IoT security  
Reglas: MQTT, edge vs cloud, dispositivos offline, seguridad TLS.

### Proyecto 07 — Ciberseguridad
**Stack:** Python, Go, Rust, Elasticsearch, SIEM, Docker  
**Skills:** `threat-detection`, `vulnerability-management`, `incident-response`, `security-hardening`  
Reglas: detección de intrusiones, CVEs, SIEM, SOAR, OWASP.

### Proyecto 08 — Gaming / Simulación
**Stack:** C++, C#, Unity/Unreal, WebSockets, Redis  
**Skills:** `game-ai`, `game-networking`, `game-optimization`, `game-assets`  
Reglas: renderizado 3D, físicas, AI de NPCs, multijugador, ECS.

### Proyecto 09 — Salud Digital (HealthTech)
**Stack:** Python, TypeScript, FastAPI, PostgreSQL, FHIR, ML  
**Skills:** FHIR integration, healthcare compliance, AI diagnostics, HL7  
Reglas: HIPAA/GDPR, FHIR, privacidad, auditoría, IA clínica.

### Proyecto 10 — Cloud Native / DevOps
**Stack:** Go, Python, Terraform, Kubernetes, Helm, Prometheus, ArgoCD  
**Skills:** K8s operations, Terraform IaC, CI/CD pipelines, observability  
Reglas: IaC, GitOps, service mesh, CI/CD, observabilidad.

---

## Cómo usar

### 1. Copiar agentes genéricos a OpenCode

```bash
cp -r Agentes/* ~/.config/opencode/agents/
```

### 2. Activar el orquestador como agente primary

Agrega a `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "orchestrator": {
      "description": "Orquestador principal del desarrollo",
      "mode": "primary",
      "temperature": 0.0,
      "steps": 50,
      "permission": {
        "read": "allow",
        "glob": "allow",
        "grep": "allow",
        "bash": "allow",
        "todowrite": "allow",
        "task": {
          "*": "deny",
          "planner": "allow",
          "dev": "allow",
          "designer": "allow",
          "tester": "allow",
          "documenter": "allow"
        },
        "question": "allow"
      }
    }
  }
}
```

### 3. Usar un proyecto específico

Para un proyecto de orquestación de IA:

```bash
cp Proyectos/03-orquestacion-ia/AGENTS.md ./AGENTS.md
cp -r Proyectos/03-orquestacion-ia/agents/* ~/.config/opencode/agents/
cp -r Proyectos/03-orquestacion-ia/skills/* .opencode/skills/
```

### 4. Invocar los agentes

```
@orchestrator Implementa una API REST en Go para procesar logs
@planner Analiza el módulo X y genera un plan de refactorización
@dev Implementa el paso 3 del plan en Python
```

---

## Licencia

MIT — libre de usar, modificar y compartir.
