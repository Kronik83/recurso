---
name: cicd-pipelines
description: Pipelines CI/CD multi-etapa con GitHub Actions/GitLab CI, security scanning, caching, artefactos, estrategias de deploy y GitOps
---

# CI/CD Pipelines Skill

## Visión General
Este skill cubre el diseño e implementación de pipelines CI/CD modernos para aplicaciones cloud native. Incluye automatización de build, test, security scanning, publicación de artefactos y despliegue con estrategias avanzadas (rolling, canary, blue-green, GitOps). El enfoque está en pipelines rápidos, seguros y confiables que entreguen valor continuamente.

## Estructura de Pipeline Multi-Etapa

```
commit → lint → build → unit test → integration test → security scan → publish → deploy staging → e2e test → deploy prod
```

### Etapas Detalladas
- **Lint**: ESLint, golangci-lint, ruff, ruff format, terraform fmt, helm lint
- **Build**: Docker build multi-stage con layer caching, compilación Go/Python/TypeScript
- **Unit Test**: pytest, go test, vitest con cobertura mínima 80%
- **Integration Test**: pruebas contra dependencias reales (DB, redis, API externas mockeadas)
- **Security Scan**: Trivy/Snyk (vulnerabilidades imágenes), pip audit/npm audit (dependencias), SonarQube (SAST)
- **Publish**: push a container registry (ECR, GCR, DockerHub, Harbor), versión semántica
- **Deploy Staging**: ArgoCD sync, Helm upgrade, kubectl apply
- **E2E Test**: Playwright, Newman, k6 en entorno staging
- **Deploy Production**: canary/blue-green con aprobación y monitoreo post-deploy

## GitHub Actions

### Workflows
```yaml
name: CI/CD Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
  test:
  build:
  security-scan:
  deploy:
    needs: [lint, test, build, security-scan]
    if: github.ref == 'refs/heads/main'
```

### Features
- **Matrix builds**: múltiples versiones de lenguaje/OS
- **Cache**: actions/cache para dependencias y Docker layers
- **Reusable workflows**: workflows compartidos entre repos
- **Environments**: reviewers, secrets, deployment branches
- **Artefactos**: upload/download entre jobs
- **Self-hosted runners**: runners personalizados para GPU o redes internas

## GitLab CI

### Características Clave
- **Stages**: paralelización y orden de ejecución
- **Rules**: condiciones de ejecución por branch, tags, paths
- **Cache**: dependencias entre jobs
- **Artifacts**: reportes, binarios, imágenes
- **Docker-in-Docker**: build de imágenes sin privilegios
- **Auto DevOps**: pipelines preconfigurados
- **Pages**: documentación y reportes

## Security Scanning

### Herramientas
| Tipo | Herramienta | Integración |
|---|---|---|
| SAST | SonarQube, Semgrep, CodeQL | GitHub Code Scanning |
| DAST | OWASP ZAP | Post-deploy scan |
| Dependency scan | Dependabot, Snyk, pip audit | PR comments |
| Container scan | Trivy, Clair, Anchore | Registry scanning |
| IaC scan | Checkov, tfsec, kics | Terraform plan |
| Secret leak | GitLeaks, TruffleHog | Pre-commit hook |

## Estrategias de Deploy en Pipeline

### Rolling Update
```yaml
- name: Deploy rolling
  run: kubectl set image deployment/app app=${{ env.IMAGE_TAG }}
```

### Canary (ArgoCD Rollout)
```yaml
- name: Promote to 50%
  run: kubectl argo rollouts promote app --percentage=50
```

### Blue/Green
- Deploy verde junto al azul, switch de tráfico cuando verde pase health checks

## Caching y Optimización
- **Docker layer caching**: buildx --cache-from/--cache-to
- **Dependencias**: checksum de lockfile como cache key
- **Mono-repo**: cambios incrementales, solo construir servicios afectados
- **Paralelización**: jobs independientes en paralelo, matrix builds
- **Tiempo límite**: failsafe timeout por etapa (ej. build: 10 min)

## Mejores Prácticas
- Pipeline como código versionado en el repo
- Secrets inyectados desde el CI/CD provider (no en archivos)
- Fail-fast: detener pipeline inmediatamente si etapa crítica falla
- Notificaciones en Slack/Teams de fallos y deploys exitosos
- Versionado semántico de artefactos (tags de imágenes Git SHA + semver)
- Aprobación manual para producción
- Monitoreo post-deploy automático (15 min de métricas de error/latencia)
- Rollback automático si métricas post-deploy degradan
