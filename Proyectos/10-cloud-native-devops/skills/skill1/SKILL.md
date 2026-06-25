---
name: kubernetes-operations
description: Gestión de clusters Kubernetes: deployments, services, ingress, HPA, operators, RBAC, network policies, storage, upgrades y troubleshooting
---

# Kubernetes Operations Skill

## Visión General
Este skill cubre la operación avanzada de clústeres Kubernetes en producción. Incluye gestión de cargas de trabajo, redes, almacenamiento, seguridad, autoescalado, actualizaciones y troubleshooting. El enfoque está en operaciones seguras, escalables y automatizadas.

## Workloads
- **Deployments**: estrategias RollingUpdate, Recreate, maxSurge/maxUnavailable
- **StatefulSets**: identidad de red estable, almacenamiento persistente por pod, orden de arranque
- **DaemonSets**: pods en cada nodo (logging, monitoreo, networking)
- **Jobs / CronJobs**: ejecución batch, parallelism, completions, backoffLimit, ttlSecondsAfterFinished
- **Pod Disruption Budgets**: garantizar disponibilidad mínima durante mantenimientos
- **HorizontalPodAutoscaler (HPA)**: escalado por CPU/memory o métricas personalizadas (Prometheus)

## Redes
- **Services**: ClusterIP, NodePort, LoadBalancer, ExternalName
- **Ingress**: paths, TLS termination, annotations para nginx/ALB/contour
- **Network Policies**: default deny, allow específicos por pod/namespace, ingress/egress rules
- **DNS**: CoreDNS, pods DNS config, headless services
- **Ingress Controllers**: nginx-ingress, contour, ALB, emissary

## Almacenamiento
- **Volumes**: emptyDir, hostPath, configMap, secret, downwardAPI
- **PersistentVolumes (PV) / PersistentVolumeClaims (PVC)**: static vs dynamic provisioning
- **StorageClasses**: gp2, gp3, ssd, encrypted, expandable
- **CSI Drivers**: EBS, EFS, GCE PD, Azure Disk, NFS, Rook/Ceph
- **Stateful storage**: StatefulSet con volumeClaimTemplates, backup con Velero

## Seguridad
- **RBAC**: Roles, ClusterRoles, RoleBindings, ClusterRoleBindings, ServiceAccounts
- **Pod Security Standards**: privileged, baseline, restricted
- **Pod Security Admission**: enforce, audit, warn modes
- **Security Context**: runAsNonRoot, readOnlyRootFilesystem, capabilities drop
- **Secrets**: Opaque, TLS, docker-registry, External Secrets Operator
- **Network Policies**: aislamiento zero-trust entre pods

## Autoescalado
- **Cluster Autoscaler**: escalado de nodos cuando pods no programables
- **HPA**: escalado horizontal por métricas (CPU, memory, custom metrics, external metrics)
- **VPA**: recomendación y ajuste automático de resource requests/limits
- **Karpenter**: escalado de nodos optimizado (AWS) con scheduling basado en restricciones

## Operators y CRDs
- **Custom Resource Definitions (CRDs)**: schema validation, subresources, versions
- **Operators**: Kubebuilder, Operator SDK, controller-runtime
- **Operators comunes**: cert-manager, prometheus-operator, ingress-nginx, external-dns
- **Patrón**: reconcile loop, watches, finalizers, status conditions

## Upgrades y Mantenimiento
- **Upgrade de cluster**: planificación, pre-checks, cordon/drain de nodos, version skew policy
- **Node maintenance**: taints, tolerations, PDBs, descheduler
- **kured (Kubernetes Reboot Daemon)**: gestión automática de reinicios de nodos por seguridad
- **Velero**: backup/restore de recursos y PVCs

## Troubleshooting
- `kubectl describe` / `kubectl get events` para eventos de recursos
- `kubectl logs --previous` para logs de containers terminados
- `kubectl exec` para debugging interactivo
- `kubectl port-forward` para acceso a servicios internos
- `kubectl top nodes/pods` para métricas de recursos
- Depuración de CrashLoopBackOff, ImagePullBackOff, Pending pods
- Diagnóstico de red: DNS, connectivity, network policies
- Herramientas: k9s, kube-ops-view, kubectx, kubens, stern
