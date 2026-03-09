# 📊 SRE Observability Stack — The Full Picture

> This guide describes the complete observability stack: how OTel feeds Prometheus + Jaeger + Loki, and how you query all of it from Grafana.

---

## The Architecture

```
                    YOUR APPLICATIONS
        (Go, Java, Python, Node.js — any language)
                          │
                          │ OTLP gRPC (traces + metrics + logs)
                          ▼
            ┌─────────────────────────────┐
            │   OTel Collector (DaemonSet) │
            │   receives OTLP from apps    │
            │   enriches with K8s metadata │
            │   batches, retries, filters  │
            └─────────────┬───────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
    TRACES           METRICS          LOGS
   ┌────────┐      ┌──────────┐     ┌──────┐
   │ Jaeger │      │Prometheus│     │ Loki │
   │        │      │  + Thanos│     │      │
   └────────┘      └──────────┘     └──────┘
          │               │               │
          └───────────────┼───────────────┘
                          │
                          ▼
                       Grafana
              (single pane of glass)
```

---

## Step 1: Instrument Your Apps with OpenTelemetry

Auto-instrument (no code changes):
```yaml
# Add to your Deployment
annotations:
  instrumentation.opentelemetry.io/inject-java: "true"    # Java
  instrumentation.opentelemetry.io/inject-python: "true"  # Python
  instrumentation.opentelemetry.io/inject-nodejs: "true"  # Node.js
```

Manual instrumentation: See the [OpenTelemetry guide](../incubating/observability/opentelemetry.md)

---

## Step 2: Deploy the OTel Collector

```bash
helm install opentelemetry-operator open-telemetry/opentelemetry-operator \
  --namespace opentelemetry-operator \
  --create-namespace

# Deploy a Collector DaemonSet
kubectl apply -f otel-collector-daemonset.yaml  # see OpenTelemetry guide for full config
```

---

## Step 3: Metrics → Prometheus + Thanos

```bash
# Install kube-prometheus-stack with Thanos sidecar
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.thanos.image=quay.io/thanos/thanos:v0.32.0 \
  --set prometheus.prometheusSpec.thanos.objectStorageConfig.existingSecret.name=thanos-objstore \
  --set prometheus.prometheusSpec.retention=2d \
  --set prometheus.prometheusSpec.externalLabels.cluster=production-us-east-1
```

---

## Step 4: Traces → Jaeger

```bash
kubectl apply -n observability -f - <<EOF
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: jaeger
spec:
  strategy: production
  storage:
    type: elasticsearch
    options:
      es:
        server-urls: https://elasticsearch.logging.svc:9200
EOF
```

---

## Step 5: Logs → Loki (or Elasticsearch)

```bash
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set promtail.enabled=true \  # DaemonSet log collector
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi
```

---

## Step 6: Grafana — Query Everything

Configure data sources in Grafana:
1. **Prometheus** → `http://kube-prometheus-stack-prometheus.monitoring.svc:9090`
2. **Thanos Query** → `http://thanos-query.monitoring.svc:9090`
3. **Jaeger** → `http://jaeger-query.observability.svc:16686`
4. **Loki** → `http://loki.monitoring.svc:3100`

---

## The Four Golden Signals — PromQL

```promql
# 1. LATENCY — P99 latency per service (< 500ms is typical target)
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)

# 2. TRAFFIC — Requests per second per service
sum(rate(http_requests_total[5m])) by (service)

# 3. ERRORS — Error rate (target < 0.1%)
sum(rate(http_requests_total{status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total[5m])) by (service)
* 100

# 4. SATURATION — CPU utilization per pod
sum(rate(container_cpu_usage_seconds_total[5m])) by (pod, namespace)
/ on (pod, namespace)
sum(kube_pod_container_resource_limits{resource="cpu"}) by (pod, namespace)
* 100
```

---

## Essential Alerts

```yaml
# Copy-paste these into your PrometheusRule
- alert: HighErrorRate
  expr: |
    sum(rate(http_requests_total{status=~"5.."}[5m])) by (service, namespace)
    /
    sum(rate(http_requests_total[5m])) by (service, namespace)
    > 0.01
  for: 5m
  labels:
    severity: critical

- alert: HighLatency
  expr: |
    histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 1
  for: 5m
  labels:
    severity: warning

- alert: PodCrashLooping
  expr: rate(kube_pod_container_status_restarts_total[15m]) * 60 * 15 > 0
  for: 5m
  labels:
    severity: warning

- alert: NodeDiskRunningFull
  expr: (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) > 0.85
  for: 10m
  labels:
    severity: warning

- alert: PVCAlmostFull
  expr: kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes > 0.85
  for: 5m
  labels:
    severity: warning
```

---

## Connecting Logs to Traces in Grafana

```go
// In your application, add trace_id to every log line
span := trace.SpanFromContext(ctx)
traceID := span.SpanContext().TraceID().String()
logger.Info("processing payment",
    zap.String("trace_id", traceID),
    zap.String("order_id", orderID),
)
```

In Grafana Loki data source settings, configure:
- **Derived fields:** Field `trace_id` links to Jaeger trace
- `{k8s_namespace_name="production"} | json | trace_id="<trace-id>"`

Now: Alert fires → Prometheus graph → click pod → Loki logs → click trace_id → Jaeger trace waterfall.
