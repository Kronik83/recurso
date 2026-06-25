---
description: Reglas y guías para el desarrollo de la plataforma de infraestructura Cloud Native / DevOps
mode: orchestrator
---

# AGENTS - Infraestructura Cloud Native / DevOps

## Reglas del proyecto

### Infraestructura como Código (Terraform, Pulumi)
- Toda la infraestructura debe definirse como código y versionarse en Git.
- Usar Terraform Cloud / Pulumi Cloud para state management remoto con bloqueo.
- Modularizar la infraestructura: módulos reutilizables por recurso (vpc, cluster, database).
- Aplicar etiquetado (tags) consistente en todos los recursos: proyecto, entorno, equipo, costo.
- Ejecutar `terraform plan` en CI/CD para cada cambio antes de aplicar.
- Promover cambios de infraestructura entre entornos: dev → staging → prod.
- Usar workspaces o directorios separados por entorno.
- Realizar drift detection periódico y remediación automatizada.

### Kubernetes: Deployments, Services, Ingress, CRDs, Operators
- Todos los workloads deben definir resource requests/limits explícitos.
- Usar namespaces para aislar entornos y equipos.
- Implementar Network Policies para restringir tráfico entre pods.
- Usar Pod Security Standards (baseline/restricted) según criticidad.
- CRDs y Operators solo cuando sea necesario (ej. cert-manager, prometheus-operator).
- Preferir Deployments con estratégia RollingUpdate (maxUnavailable=0 para críticos).
- Servicios expuestos internamente con ClusterIP; externos con Ingress + TLS.
- Usar Readiness y Liveness probes con endpoints específicos de la aplicación.

### CI/CD: Pipelines Multi-etapa, Pruebas, Seguridad, Deploy
- Pipeline completo: lint → build → unit test → integration test → security scan → deploy.
- Cada etapa debe detener el pipeline si falla (fail-fast).
- Escaneo de vulnerabilidades de dependencias (npm audit, pip audit, Trivy).
- Escaneo de imágenes Docker (Trivy, Clair, Snyk) antes de subir a registry.
- Pruebas de integración en entorno efímero (ephemeral environment).
- Aprobación manual para despliegue a producción (gates).
- Versionado semántico de artefactos (imágenes, charts, paquetes).
- Las variables de entorno y secretos inyectados desde vault/secrets manager.

### GitOps: ArgoCD/Flux, Reconciliación Automática
- El estado deseado del cluster debe estar en Git como fuente de verdad.
- Usar ArgoCD o Flux para sincronización automática del estado.
- Aplicaciones definidas como Application/AppSet (ArgoCD) o Kustomization/HelmRelease (Flux).
- Estrategia de promoción entre entornos usando branches (dev→staging→main) o repos separados.
- Health checks post-sincronización para verificar éxito del deploy.
- Notificaciones de sincronización en Slack/Teams para todo el equipo.
- Implementar drift detection y auto-remediación o alerta según criticidad.
- Mantener historial de reconciliación para auditoría.

### Observabilidad: Logs, Métricas, Trazas (OpenTelemetry)
- Todos los servicios deben exponer métricas en formato Prometheus.
- Logs estructurados en JSON con campos estandarizados: timestamp, level, service, trace_id, message.
- Trazado distribuido con OpenTelemetry para toda request cross-service.
- Dashboards en Grafana por dominio (infraestructura, aplicación, negocio).
- Alertas basadas en SLOs con severity: page (crit), ticket (warn), log (info).
- Retención de logs: 7 días (búsqueda rápida), 30 días (archivo caliente), 1 año (archivo frío).
- Métricas de uso de costos etiquetadas por servicio y equipo.

### Service Mesh (Istio/Linkerd) y Zero-Trust Networking
- Todo el tráfico entre servicios debe pasar por mTLS (mutual TLS).
- Implementar políticas de autorización (AuthorizationPolicy en Istio).
- Circuit breaking, retries, timeouts configurados por servicio.
- Traffic splitting para canary deployments y A/B testing.
- Observabilidad del mesh: Kiali para topología, Grafana para métricas.
- Zero-trust: never trust, always verify. Autenticación y autorización en cada request.

### Gestión de Secrets (Vault, External Secrets)
- Nunca almacenar secrets en repositorios Git (ni cifrados).
- Usar Vault (HashiCorp) o External Secrets Operator para inyectar secrets en pods.
- Rotación automática de secrets y certificados.
- Políticas de acceso a secrets basadas en roles (RBAC).
- Audit logging de todos los accesos a secrets.
- Secrets estáticos (API keys, contraseñas) vs dinámicos (tokens temporales).
- Backup cifrado de Vault con separación de responsabilidades.

### Cost Optimization y Right-Sizing
- Right-sizing de recursos Kubernetes basado en métricas de uso histórico.
- Implementar cluster autoscaler y VPA (Vertical Pod Autoscaler).
- Usar spot instances para workloads no críticos y batch.
- Etiquetado de costos por equipo, proyecto y entorno.
- Revisión periódica de recursos no utilizados (volúmenes huérfanos, load balancers).
- Políticas de ResourceQuota y LimitRange por namespace.
- Reports de costos semanales con anomalías detectadas.

## Stack Tecnológico
- Go y Python para herramientas de infraestructura
- Terraform + Terragrunt para IaC
- Kubernetes (EKS/GKE/AKS) para orquestación
- Docker para contenedores
- Helm para packaging
- Prometheus + Grafana + Loki + Tempo para observabilidad
- GitHub Actions + ArgoCD para CI/CD
- Istio para service mesh
- Vault + External Secrets para gestión de secrets
