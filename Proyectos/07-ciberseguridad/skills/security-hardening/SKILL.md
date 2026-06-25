---
name: Security Hardening
description: Hardening de sistemas operativos, redes, contenedores, Kubernetes y cloud basado en benchmarks CIS, guías NIST y mejores prácticas de seguridad.
---

# Security Hardening

## Descripción general

El hardening de seguridad es el proceso de asegurar sistemas reduciendo su superficie de ataque. Este skill cubre la aplicación automatizada de benchmarks CIS para Linux, Windows, Docker, Kubernetes y cloud providers, así como la verificación continua del cumplimiento.

## Principios de hardening

1. **Principio de mínimo privilegio**: Solo los permisos necesarios para la función
2. **Defense in depth**: Múltiples capas de seguridad superpuestas
3. **Default deny**: Todo lo que no está explícitamente permitido está prohibido
4. **Reducir superficie de ataque**: Deshabilitar servicios, puertos y funcionalidades no necesarias
5. **Secure by default**: Configuraciones seguras desde la instalación
6. **Fail secure**: Ante fallo, el sistema debe volverse más restrictivo

## Hardening de Linux

### CIS Benchmark Ubuntu 22.04 LTS - Level 1 & 2

```bash
# 1. Filesystem Configuration
chmod 644 /etc/passwd
chmod 000 /etc/shadow
chmod 000 /etc/gshadow
chmod 644 /etc/group
chmod 750 /home/*  # Level 2

# 2. Services
systemctl disable avahi-daemon
systemctl disable cups
systemctl disable rpcbind
systemctl mask --now systemd-timesyncd  # Use chrony instead

# 3. Network Configuration
sysctl -w net.ipv4.ip_forward=0
sysctl -w net.ipv4.conf.all.send_redirects=0
sysctl -w net.ipv4.conf.default.send_redirects=0
sysctl -w net.ipv4.conf.all.accept_source_route=0
sysctl -w net.ipv4.conf.all.accept_redirects=0
sysctl -w net.ipv4.conf.all.secure_redirects=0
sysctl -w net.ipv4.tcp_syncookies=1
sysctl -w net.ipv4.conf.all.rp_filter=1

# 4. Logging and Auditing
apt install auditd audispd-plugins -y
auditctl -e 1
ausearch -m avc,user_* -ts today

# 5. Access Control
apt install apparmor apparmor-profiles -y
aa-enforce /etc/apparmor.d/*

# 6. System Maintenance
apt update && apt upgrade -y
unattended-upgrades --dry-run
```

### Script de hardening automatizado

```python
#!/usr/bin/env python3
"""
cis_hardening.py - Aplica hardening CIS a Linux
"""
import subprocess
import argparse

class CISHardening:
    def __init__(self, level=1, dry_run=False):
        self.level = level
        self.dry_run = dry_run
        self.changes = []
        self.errors = []

    def run_command(self, cmd, description):
        if self.dry_run:
            print(f"[DRY-RUN] {description}: {cmd}")
            self.changes.append({"cmd": cmd, "desc": description})
            return True
        try:
            result = subprocess.run(cmd, shell=True, check=True,
                                    capture_output=True, text=True)
            self.changes.append({"cmd": cmd, "desc": description, "status": "ok"})
            return True
        except subprocess.CalledProcessError as e:
            self.errors.append({"cmd": cmd, "desc": description, "error": e.stderr})
            return False

    def apply_kernel_params(self):
        params = {
            "net.ipv4.ip_forward": "0",
            "net.ipv4.conf.all.rp_filter": "1",
            "net.ipv4.tcp_syncookies": "1",
            "net.ipv6.conf.all.disable_ipv6": "1",
        }
        for param, value in params.items():
            self.run_command(
                f"sysctl -w {param}={value}",
                f"Set kernel param {param}={value}"
            )

    def apply(self):
        self.apply_kernel_params()
        # ... más funciones de hardening
        print(f"Applied {len(self.changes)} changes with {len(self.errors)} errors")
```

## Hardening de Windows Server

```powershell
# PowerShell script para hardening CIS Windows Server 2022

# 1. Account Policies
net accounts /minpwlen:14
net accounts /maxpwage:90
net accounts /lockoutthreshold:5
net accounts /lockoutduration:30

# 2. User Rights
# Deny log on through Remote Desktop Services
secedit /configure /db secedit.sdb /cfg user_rights.inf

# 3. Security Options
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
    -Name "LimitBlankPasswordUse" -Value 1
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
    -Name "RestrictAnonymous" -Value 1

# 4. Windows Defender
Set-MpPreference -DisableRealtimeMonitoring $false
Set-MpPreference -PUAProtection Enabled
Add-MpPreference -ExclusionExtension ".ps1"  # Remove after testing

# 5. Firewall
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
New-NetFirewallRule -DisplayName "Block Inbound SMB" -Direction Inbound `
    -Protocol TCP -LocalPort 445 -Action Block

# 6. Audit Policy
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

## Hardening de Docker

### Dockerfile seguro

```dockerfile
FROM alpine:3.20 AS base
RUN apk add --no-cache ca-certificates tzdata

FROM scratch
COPY --from=base /etc/ssl/certs /etc/ssl/certs
COPY --from=base /usr/share/zoneinfo /usr/share/zoneinfo

# Ejecutar como no-root
ARG USER=appuser
RUN adduser -D -H -u 1000 $USER
USER $USER

# Read-only filesystem
COPY --chown=appuser:appuser app /app
WORKDIR /app

# No shell, no package manager
HEALTHCHECK --interval=30s --timeout=3s CMD ["/app/healthcheck"]
ENTRYPOINT ["/app/server"]
```

### Docker Compose hardening

```yaml
version: '3.8'
services:
  app:
    image: myapp:secured
    read_only: true
    security_opt:
      - no-new-privileges:true
      - seccomp=seccomp-profile.json
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    tmpfs:
      - /tmp:noexec,nosuid,size=100M
    user: "1000:1000"
    deploy:
      resources:
        limits:
          cpus: '0.50'
          memory: 512M
```

### Docker Bench Security

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  docker/docker-bench-security --check 1.0,2.0,4.0,5.0
```

## Hardening de Kubernetes

### Pod Security Standards

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: production
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
  containers:
  - name: app
    image: myapp:secured
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
      readOnlyRootFilesystem: true
```

### kube-bench

```bash
kube-bench run --targets master,node --version 1.28 --check 1.0,2.0,3.0,4.0,5.0
```

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - port: 8080
          protocol: TCP
```

## Hardening de Cloud

### AWS

```terraform
# Security Group restrictivo
resource "aws_security_group" "restrictive" {
  name        = "restrictive-sg"
  description = "Security group restrictivo - solo puertos necesarios"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["10.0.0.0/8"]
  }
}

# S3 Block Public Access
resource "aws_s3_account_public_access_block" "block" {
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### GCP

```bash
# IAM policies restrictivas
gcloud projects set-iam-policy my-project policy.yaml

# VPC Service Controls
gcloud access-context-manager perimeters create my-perimeter \
  --title="My Perimeter" \
  --resources="projects/my-project" \
  --restricted-services="storage.googleapis.com"
```

## Verificación de hardening

### OpenSCAP
```bash
# Evaluar perfil CIS en Ubuntu
oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_level2_server \
  --results-arf results.xml \
  --report report.html \
  /usr/share/xml/scap/ssg/content/ssg-ubuntu2204-ds.xml

# Parsear resultados
oscap xccdf generate report results.xml > report.html
```

### Cumplimiento por score

| Score CIS | Estado | Acción |
|-----------|--------|--------|
| 95-100% | Compliant | Monitoreo continuo |
| 85-94% | Acceptable | Plan de mejora en 90 días |
| 70-84% | Needs improvement | Plan de remediación en 30 días |
| < 70% | Non-compliant | Remediar inmediatamente |

## Automatización con Ansible

```yaml
---
- name: Aplicar hardening CIS Linux
  hosts: all
  become: yes
  vars:
    cis_level: 2
  roles:
    - role: devsec.hardening.os_hardening
      vars:
        sysctl_overwrite:
          net.ipv4.ip_forward: 0
          net.ipv4.conf.all.rp_filter: 1
        auth_pw_min_len: 14
    - role: devsec.hardening.ssh_hardening
      vars:
        ssh_permit_root_login: "no"
        ssh_password_authentication: "no"
        ssh_usedns: "no"
```
