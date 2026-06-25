---
name: observability
description: Observabilidad cloud native con Prometheus, Grafana, Loki, Tempo, OpenTelemetry, alerting y dashboards para métricas, logs y trazas
---

# Observability Skill

## Visión General
Este skill cubre la implementación completa de observabilidad en plataformas cloud native. Incluye recolección, almacenamiento, consulta y visualización de métricas, logs y trazas distribuidas, así como alertas basadas en SLOs, dashboards por rol, y correlación entre los tres pilares de observabilidad.

## Los Tres Pilares

```
        Métricas (Prometheus) ─────→ Grafana ←──── Logs (Loki)
                 │                                      │
                 └────────── Trazas (Tempo) ────────────┘
                           Correlación Unificada
```

## Prometheus (Métricas)

### Recolección
- **Arquitectura**: Prometheus server con service discovery (Kubernetes SD)
- **ServiceMonitors / PodMonitors**: auto-descubrimiento de targets con etiquetas
- **Métricas por defecto**: kube-state-metrics, node-exporter, cAdvisor
- **Exporters**: postgres-exporter, redis-exporter, nginx-exporter, blackbox-exporter
- **Pushgateway**: métricas de jobs batch

### Almacenamiento
- **Local**: TSDB con retención configurable (15d por defecto)
- **Escalabilidad**: Thanos / Cortex / Mimir para multi-tenant y almacenamiento en object store
- **Compresión**: blocks de 2h, compaction, downsampling

### Consultas (PromQL)
- **Métricas RED**: Rate, Errors, Duration
- **Four Golden Signals**: Latency, Traffic, Errors, Saturation
- **USE Method**: Utilization, Saturation, Errors (recursos)
- **Operadores**: rate(), increase(), histogram_quantile(), avg_over_time()

## Grafana (Visualización)

### Dashboards
- **Por rol**: SRE (cluster), desarrollador (servicio), negocio (SLOs, costos)
- **Por dominio**: infraestructura, aplicación, red, seguridad
- **Estándares**: Kubernetes cluster, Node Exporter, Blackbox, Loki, Tempo
- **Variables**: datasource, namespace, service, pod, intervalo de tiempo

### Alertas
- **Grafana Alerts**: unified alerting con silenciamiento, routing, grouping
- **Alert rules**: basadas en PromQL, evaluadas por Grafana o AlertManager
- **Notificaciones**: Slack, PagerDuty, OpsGenie, email, webhook

## Loki (Logs)

### Arquitectura
- **Agentes**: Promtail / Grafana Alloy como DaemonSet en cada nodo
- **Etiquetado**: labels para indexación mínima (namespace, pod, container, service)
- **Almacenamiento**: chunks comprimidos en object store (S3/GCS/MinIO)
- **Escalabilidad**: Loki microservices mode (distributor, ingester, querier, compactor)

### Consultas (LogQL)
- **Filtros**: `{namespace="prod"} |= "error" |= "trace_id=abc123"`
- **Métricas**: `rate({namespace="prod"} |= "error" [5m])`
- **Parser**: `logfmt`, `json`, `regexp` para extracción de campos
- **Agregación**: `sum by(service) (rate(...))`

## Tempo (Trazas Distribuidas)

### Recolección
- **OpenTelemetry SDK**: instrumentación de servicios Go, Python, TypeScript
- **OTLP Exporter**: exportación vía gRPC/HTTP al OpenTelemetry Collector
- **Muestreo**: head-based (probabilístico), tail-based (por tasa o por error)

### Almacenamiento
- **Backend**: object store (S3/GCS/GCS) + Tempo microservices
- **Búsqueda**: por service name, duration, tags, trace ID
- **Correlación**: Tempo datasource en Grafana → links a logs y métricas

## OpenTelemetry

### Instrumentación
```python
from opentelemetry import trace
from opentelemetry.instrumentation.flask import FlaskInstrumentor

tracer = trace.get_tracer(__name__)
with tracer.start_as_current_span("process"):
    ...
```

### Propagación de Contexto
- **Formato**: W3C Trace Context (traceparent, tracestate)
- **Propagation**: HTTP headers, gRPC metadata, message queues
- **Atributos semánticos**: http.method, http.url, db.system, messaging.system

### Exporters
- **OTLP gRPC/HTTP**: al OpenTelemetry Collector
- **OpenTelemetry Collector**: pipeline receivers → processors → exporters
- **Exporters destino**: Tempo, Loki, Prometheus, Jaeger, Zipkin, Datadog

## Alerting y SLOs

### SLOs (Service Level Objectives)
- **SLI → SLO → Error Budget**: definición de indicadores y objetivos
- **Ejemplos**: latencia p99 < 200ms (99% de requests), error rate < 0.1%, uptime > 99.99%
- **Multi-window, multi-burn-rate alerts**: detección rápida de consumo de error budget

### Severidad de Alertas
| Severidad | Tiempo de respuesta | Canal |
|---|---|---|
| Critical (page) | 5 min | PagerDuty + Slack |
| Warning (ticket) | 30 min | Slack + email |
| Info (log) | Próximo día hábil | Slack channel |

## Dashboards Recomendados
1. **Kubernetes Cluster Overview**: nodos, pods, namespace resource usage
2. **Service RED Dashboard**: rate, errors, duration por servicio
3. **HTTP API Dashboard**: latencia p50/p95/p99, status codes, request rate
4. **Database Dashboard**: conexiones, queries, slow queries, replication lag
5. **Network Dashboard**: throughput, packet loss, connections by state
6. **Cost Dashboard**: costos por namespace, servicio, proveedor
7. **SLO Dashboard**: burn rate, error budget remaining, cumplimiento histórico
