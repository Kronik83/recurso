---
description: Diseño arquitectónico de la plataforma Cloud Native / DevOps
---

# Design Document - Infraestructura Cloud Native / DevOps

## Visión de la Plataforma
Plataforma integral de infraestructura cloud native que permite a los equipos de desarrollo desplegar, operar y escalar microservicios de forma automatizada, segura y observable. La plataforma implementa principios de GitOps, infraestructura como código, service mesh con zero-trust, y un stack completo de observabilidad, todo orquestado desde pipelines CI/CD multi-etapa con gates de seguridad y calidad.

## Arquitectura de Microservicios con Service Mesh

```
┌───────────────────────────────────────────────────────────────┐
│                         Service Mesh (Istio)                  │
│              mTLS | Traffic Mgmt | Observability              │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │  Service │  │ Service  │  │ Service  │  │ Service  │       │
│  │    A     │  │    B     │  │   C      │  │   D      │       │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │
│       │             │             │             │             │
│  ┌────┴─────────────┴─────────────┴─────────────┴───────┐     │
│  │                  API Gateway (Istio Ingress)         │     │
│  └──────────────────────────┬───────────────────────────┘     │
│                             │                                 │
│  ┌──────────────────────────┴───────────────────────────┐     │
│  │         External DNS (ExternalDNS + cert-manager)    │     │
│  └──────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

### Capas de la Plataforma

1. **Capa de Infraestructura**: VPC, subnets, clusters Kubernetes, bases de datos administradas
2. **Capa de Red**: Service Mesh, ingresses, network policies, DNS, certificados TLS
3. **Capa de Orquestación**: Kubernetes con autoescalado, scheduling, resource management
4. **Capa de Aplicación**: Microservicios con sidecars Envoy, health checks, readiness
5. **Capa de Observabilidad**: Métricas, logs, trazas, dashboards, alertas
6. **Capa de CI/CD**: Pipelines, GitOps, artefactos, security scanning
7. **Capa de Seguridad**: Gestión de secrets, políticas de acceso, cifrado, auditoría

### Componentes del Service Mesh (Istio)
- **Envoy Proxy**: sidecar inyectado en cada pod para todo el tráfico north-south y east-west
- **Pilot**: discovery de servicios, configuración de enrutamiento
- **Citadel**: emisión y rotación de certificados mTLS
- **Galley**: validación de configuración de mesh
- **Kiali**: topología de servicios y visualización de tráfico
- **Jaeger/Zipkin**: tracing distribuido de requests cross-service

## Estrategia de Despliegue

### Blue/Green Deployment
- Dos entornos completos (blue y green) con balanceador alternando tráfico.
- Switch instantáneo: 100% blue → 100% green sin downtime.
- Ideal para cambios mayores que requieren rollback inmediato.
- Costo: duplicación de recursos durante el deploy.

### Canary Deployment
- Despliegue gradual: 5% → 25% → 50% → 100% de tráfico a nueva versión.
- Monitoreo continuo de métricas (errores, latencia) en cada paso.
- Rollback automático si métricas degradan.
- Ideal para cambios incrementales y pruebas en producción.
- Implementado con VirtualService (Istio) para traffic splitting.

### Rolling Update
- Actualización progresiva de pods: maxSurge=25%, maxUnavailable=25%.
- Controlado por Kubernetes Deployment strategy.
- Zero downtime si readiness probes están configuradas correctamente.
- Rollback mediante `kubectl rollout undo`.

### Estrategia General
| Tipo de Cambio | Estrategia | Rollback | Tiempo |
|---|---|---|---|
| Bug fix | Rolling update | Automático | Minutos |
| Feature menor | Canary (10→50→100%) | Canary abort | Horas |
| Feature mayor | Blue/Green | Switch DNS | Segundos |
| Infraestructura | Terraform workspace | `terraform destroy` plan previo | Minutos |
| Configuración | GitOps sync | Revert commit | Minutos |

## Pipeline CI/CD Completo

```
Commit → Lint → Build → Unit Test → Integration Test → Security Scan → Deploy Staging → E2E → Deploy Prod
```

### Etapas Detalladas

1. **Commit**: Push a branch o PR a main desencadena pipeline
2. **Lint**: ESLint, golangci-lint, ruff, checkov (Terraform), helm lint
3. **Build**: Docker build multi-stage con cache, push a registry (ECR/GCR/DockerHub)
4. **Unit Test**: Pruebas unitarias con cobertura mínima 80%, publish coverage report
5. **Integration Test**: Pruebas contra dependencias reales en entorno efímero
6. **Security Scan**: Trivy/Clair para imágenes, Snyk para dependencias, SonarQube para SAST
7. **Deploy Staging**: ArgoCD sync a namespace staging, smoke tests
8. **E2E**: Pruebas end-to-end automatizadas (Playwright/Cypress para web, Postman/Newman para APIs)
9. **Performance Test**: Pruebas de carga con k6, verificación de SLOs
10. **Approval Gate**: Aprobación manual para producción (o automática si configuración lo permite)
11. **Deploy Production**: ArgoCD sync con estrategia canary/blue-green
12. **Post-deploy**: Smoke tests en producción, monitoreo de métricas 15 min

### Herramientas del Pipeline
| Función | Herramienta |
|---|---|
| CI | GitHub Actions / GitLab CI |
| Container Registry | ECR / GCR / Harbor |
| Security Scan | Trivy, Snyk, SonarQube, Checkov |
| Performance | k6 |
| GitOps | ArgoCD / Flux |
| E2E | Playwright, Newman |

## Stack de Observabilidad

### Prometheus + Grafana (Métricas)
- Prometheus recolección de métricas de Kubernetes, Istio, aplicaciones
- ServiceMonitor y PodMonitor para descubrimiento automático de targets
- Métricas RED: Rate, Errors, Duration para cada servicio
- FOUR golden signals: Latency, Traffic, Errors, Saturation
- Grafana dashboards: cluster, namespace, servicio, pod, negocio
- Alertas con AlertManager: routing a Slack, PagerDuty, OpsGenie

### Loki (Logs)
- Log aggregation sin índice (etiquetas + timestamp)
- Promtail como agente de recolección en cada nodo
- LogQL para consultas similares a PromQL
- Retención configurable por entorno
- Correlación métricas-logs-traces con Grafana

### Tempo (Trazas)
- OpenTelemetry Collector para recolección de trazas
- Muestreo probabilístico (head-based) y por tasa (tail-based)
- Almacenamiento: object storage (S3/GCS/MinIO) + Tempo
- Búsqueda por: service name, duration, tags, trace ID
- Integración con Grafana: tempo datasource → logs → metrics

### OpenTelemetry
- SDKs instrumentados en Go, Python, TypeScript
- Propagación de contexto: W3C Trace Context
- Exporters: OTLP gRPC a OpenTelemetry Collector
- Atributos semánticos estándar para HTTP, gRPC, SQL, Redis
- Sample rate configurable por servicio y endpoint

## Políticas de Red, Seguridad y Compliance

### Políticas de Red Kubernetes
- Deny-all default entre namespaces
- Allow específicos por aplicación (NetworkPolicy)
- Egress controlado: solo a servicios aprobados (bases de datos, APIs externas)
- Ingress desde internet solo a través de ingress gateway (Istio)

### Security Posture
- Pod Security Admission: baseline para general, restricted para críticos
- OPA/Gatekeeper o Kyverno para políticas de seguridad personalizadas
- Restricción de containers: no privileged, read-only root filesystem, drop all capabilities
- ImagePullPolicy: Always (asegura que siempre se use la última imagen escaneada)
- Seccomp y AppArmor profiles predeterminados

### Cumplimiento
- SOC 2: controles de seguridad, disponibilidad, confidencialidad
- ISO 27001: gestión de seguridad de la información
- PCI DSS (si aplica): segmentación de red, cifrado, logging
- Controles mapeados a CIS Benchmark para Kubernetes

## Disaster Recovery y Backup

### Estrategia
- Multi-AZ dentro de región para alta disponibilidad
- Backups automáticos de etcd (Kubernetes) y bases de datos
- Velero para backup y restore de recursos Kubernetes y volúmenes PVC
- Backup cifrado en object storage cross-región
- Pruebas de restore mensuales automatizadas

### RPO y RTO
| Componente | RPO | RTO |
|---|---|---|
| Kubernetes (etcd) | 1 hora | 30 min |
| Bases de datos | 5 min (WAL) | 15 min |
| Volúmenes persistentes | 24 horas | 4 horas |
| Configuración | < 1 min (Git) | 10 min |
| Secrets | Inmediato (Vault) | 5 min |

### Plan de Continuidad
- Disaster recovery runbook documentado y probado trimestralmente
- Cross-region failover con DNS failover automático
- Data replication síncrona intra-región, asíncrona cross-región
- Entorno de DR con capacidad reducida pero escalable bajo demanda

## Estrategia Multi-Cloud / Hybrid Cloud

### Modelo Multi-Cloud (AWS + GCP + Azure)
- Abstracción de proveedor cloud mediante Terraform providers
- Kubernetes con EKS (AWS), GKE (GCP), AKS (Azure) - misma configuración
- Object storage: S3 ↔ GCS ↔ Blob Storage con sincronización
- Service mesh unificado para tráfico cross-cloud
- Evitar vendor lock-in: usar servicios managed solo cuando no haya alternativa open-source

### Hybrid Cloud (On-Premise + Cloud)
- Cluster Kubernetes on-premise (Rancher / OpenShift) conectado vía VPN/Hybrid Connect
- Workloads stateful on-premise, stateless en cloud
- Bursting a cloud para picos de demanda (cluster autoscaler con nodos cloud)
- Replicación de imágenes de registro Docker entre on-premise y cloud registry
- Service mesh extendido cross-cluster con Istio multi-cluster
