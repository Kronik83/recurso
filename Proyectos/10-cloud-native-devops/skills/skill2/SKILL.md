---
name: terraform-iac
description: Infraestructura como código con Terraform: módulos reutilizables, state management, workspaces, providers, terragrunt, validación y CI/CD
---

# Terraform IaC Skill

## Visión General
Este skill cubre el uso de Terraform como herramienta principal de infraestructura como código. Incluye diseño de módulos reutilizables, gestión de estado remoto, organización multi-entorno, integración con múltiples proveedores cloud, validación automatizada y mejores prácticas de seguridad y colaboración.

## Módulos Terraform Reutilizables
- **Estructura**: `modules/<name>/` con `main.tf`, `variables.tf`, `outputs.tf`, `README.md`
- **Versionado**: semver para módulos, registro en módulo registry (público o privado)
- **Composición**: módulos anidados, dependencias, data sources para referencias
- **Inputs**: tipos, validación, sensitive, nullable, description, default
- **Outputs**: solo los necesarios para dependencias, documentados

## State Management
- **Backend remoto**: S3 + DynamoDB, GCS, Azure Storage, Terraform Cloud
- **State locking**: DynamoDB/Bigtable para prevenir corrupción por concurrencia
- **Workspaces**: multi-entorno (dev/staging/prod) con variables separadas
- **Terraform Cloud**: remote operations, runs, plan/policy checks, cost estimation
- **Terragrunt**: DRY configuration, include blocks, dependency management

## Providers y Recursos
- **AWS**: VPC, EC2, EKS, RDS, S3, IAM, Lambda, ElastiCache, Route53
- **GCP**: GKE, Cloud SQL, GCS, VPC, IAM, Cloud Run, Cloud DNS
- **Azure**: AKS, Azure SQL, Storage Account, VNet, RBAC, DNS
- **Kubernetes**: namespaces, deployments, services usando helm_release y kubectl_manifest
- **Helm**: helm_release provider para despliegue de charts

## Organización Multi-Entorno
```
infra/
├── modules/          # Módulos reutilizables
├── dev/              # Directorio de entorno dev
│   ├── main.tf
│   ├── variables.tf  # Valores específicos de dev
│   └── terraform.tfvars
├── staging/
└── prod/
```

## Validación y CI/CD
- `terraform fmt -check` para formateo consistente
- `terraform validate` para sintaxis y tipos
- `tflint` para mejores prácticas y reglas adicionales
- `checkov` / `tfsec` para análisis de seguridad
- `infracost` para estimación de costos de cambios
- Plan en PR: `terraform plan` como comentario automático
- Apply automático en main (staging) o manual (prod)

## Gestión de Secretos
- Variables sensibles con `sensitive = true`
- No hardcodear secrets en tfvars
- Usar Vault / AWS Secrets Manager / GCP Secret Manager como data sources
- Variable sets en Terraform Cloud para secretos compartidos

## Mejores Prácticas
- Etiquetado (tags) consistente en todos los recursos
- Uso de `for_each` vs `count` para recursos similares
- Remote state con `terraform_remote_state` solo para outputs compartidos
- Evitar hardcoding: usar variables y locals
- Preferir data sources sobre asumir convenciones de nombres
- Módulos atómicos y específicos (single responsibility)
- Documentar preconditions y postconditions en Terraform 1.2+
