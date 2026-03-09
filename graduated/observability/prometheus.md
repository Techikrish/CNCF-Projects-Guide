# 📈 Prometheus

> **Maturity:** 🟢 Graduated | **Category:** Metrics & Alerting
> **Language:** Go | **License:** Apache 2.0 | **Created by:** SoundCloud (2012) | **Donated to CNCF:** 2016

---

## 🧠 What Is Prometheus and Why Does It Exist?

In 2012, SoundCloud needed to monitor hundreds of microservices. Traditional monitoring (Nagios, Graphite) was designed for static infrastructure — you defined servers ahead of time. But microservices come and go. Pod IPs change. You can't pre-configure monitoring for something that didn't exist 10 seconds ago.

Prometheus was built for **dynamic environments**. Its revolutionary idea: instead of services pushing metrics to a central server, Prometheus **pulls** (scrapes) metrics from services on a schedule. Services expose a `/metrics` HTTP endpoint, and Prometheus discovers and scrapes them automatically via service discovery.

**Why this matters for Kubernetes:** When a new pod starts, Prometheus discovers it via Kubernetes service discovery and starts scraping it within 30 seconds. When the pod dies, Prometheus stops scraping it. Zero manual configuration.

---

## 🏗️ How Prometheus Works

```
Kubernetes Cluster
┌─────────────────────────────────────────────────────┐
│                                                     │
│  payment-service:8080/metrics  ──┐                  │
│  fraud-service:8080/metrics    ──┤                  │
│  db-exporter:9187/metrics      ──┤                  │
│  node-exporter:9100/metrics    ──┤                  │
│                                  │ HTTP scrape      │
│                                  ▼ (pull model)     │
│  ┌──────────────────────────────────────────────┐   │
│  │              Prometheus Server               │   │
│  │                                              │   │
│  │  Service Discovery → Scrape Targets          │   │
│  │  TSDB (local storage, 15 days default)       │   │
│  │  PromQL engine (query language)              │   │
│  │  Rules engine (recording + alerting rules)   │   │
│  │  AlertManager (dedup, route, notify)         │   │
│  └──────────────────────────────────────────────┘   │
│          │                    │                     │
│          ▼                    ▼                     │
│       Grafana            PagerDuty/Slack/Email       │
│    (visualization)          (alerts)                │
└─────────────────────────────────────────────────────┘
```

### The Data Model

Prometheus stores **time series** — a combination of a metric name and a set of key-value labels.

```
# Format: metric_name{label1="value1", label2="value2"} value timestamp
http_requests_total{method="POST", path="/payments", status="200"} 1847 1704067200000
http_requests_total{method="POST", path="/payments", status="500"} 12   1704067200000
http_requests_total{method="GET",  path="/health",   status="200"} 5293 1704067200000

# These are THREE different time series — same metric, different labels
```

**Labels are powerful:** You can query "give me all 500 errors across all services" or "give me all requests to the /payments path regardless of method" — because labels are indexed and filterable.

### Metric Types

| Type | What It Is | Example |
|---|---|---|
| **Counter** | Always goes up, reset on restart | `http_requests_total`, `bytes_sent_total` |
| **Gauge** | Can go up or down | `memory_usage_bytes`, `active_connections` |
| **Histogram** | Buckets + sum + count for percentiles | `http_request_duration_seconds` |
| **Summary** | Like histogram but percentiles pre-calculated | Legacy, prefer Histogram |

---

## 🔧 Exposing Metrics From Your Application

### Go Application
```go
import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    // Counter: track every payment attempt
    paymentsTotal = promauto.NewCounterVec(prometheus.CounterOpts{
        Name: "payments_total",
        Help: "Total number of payment attempts",
    }, []string{"status", "currency"})  // labels

    // Histogram: measure payment processing time
    paymentDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
        Name:    "payment_processing_duration_seconds",
        Help:    "Time to process a payment",
        Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5},
    }, []string{"payment_method"})

    // Gauge: current queue depth
    queueDepth = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "payment_queue_depth",
        Help: "Number of payments waiting to be processed",
    })
)

func processPayment(w http.ResponseWriter, r *http.Request) {
    timer := prometheus.NewTimer(paymentDuration.WithLabelValues("card"))
    defer timer.ObserveDuration()

    queueDepth.Inc()
    defer queueDepth.Dec()

    err := charge(r.Context())
    if err != nil {
        paymentsTotal.WithLabelValues("failed", "USD").Inc()
        return
    }
    paymentsTotal.WithLabelValues("success", "USD").Inc()
}

func main() {
    http.Handle("/metrics", promhttp.Handler())  // expose at /metrics
    http.HandleFunc("/payments", processPayment)
    http.ListenAndServe(":8080", nil)
}
```

The `/metrics` endpoint output looks like:
```
# HELP payments_total Total number of payment attempts
# TYPE payments_total counter
payments_total{currency="USD",status="failed"} 12
payments_total{currency="USD",status="success"} 1847

# HELP payment_processing_duration_seconds Time to process a payment
# TYPE payment_processing_duration_seconds histogram
payment_processing_duration_seconds_bucket{payment_method="card",le="0.1"} 1200
payment_processing_duration_seconds_bucket{payment_method="card",le="0.5"} 1700
payment_processing_duration_seconds_bucket{payment_method="card",le="1"}   1830
payment_processing_duration_seconds_bucket{payment_method="card",le="+Inf"} 1847
payment_processing_duration_seconds_sum{payment_method="card"} 283.4
payment_processing_duration_seconds_count{payment_method="card"} 1847
```

---

## 🔧 Installing Prometheus on Kubernetes

The recommended way is **kube-prometheus-stack** (includes Prometheus, Alertmanager, Grafana, and pre-built dashboards/alerts for K8s):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=fast-ssd \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set grafana.adminPassword=changeme-use-secret-in-prod
```

### Configure Scraping of Your Services
```yaml
# Tell Prometheus to scrape services with annotation prometheus.io/scrape: "true"
# Most helm charts already add these annotations

# OR use ServiceMonitor CRD (preferred in kube-prometheus-stack)
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payment-service
  namespace: monitoring
  labels:
    release: kube-prometheus-stack   # must match Prometheus selector
spec:
  namespaceSelector:
    matchNames: [production]
  selector:
    matchLabels:
      app: payment-service
  endpoints:
  - port: http            # name of the port in the Service
    path: /metrics
    interval: 30s
    scrapeTimeout: 10s
```

---

## 📊 PromQL — The Query Language

PromQL is what makes Prometheus powerful. You use it in Grafana dashboards and alerting rules.

### The Four Golden Signals (SRE standard)

```promql
# ── 1. LATENCY — P99 request duration ──────────────────────────────────────
# "99% of requests complete in under X seconds"
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{namespace="production"}[5m]))
  by (le, service)
)

# ── 2. TRAFFIC — Requests per second ────────────────────────────────────────
sum(rate(http_requests_total{namespace="production"}[5m])) by (service)

# ── 3. ERRORS — Error rate percentage ───────────────────────────────────────
# "% of requests that returned 5xx"
sum(rate(http_requests_total{namespace="production", status=~"5.."}[5m])) by (service)
/
sum(rate(http_requests_total{namespace="production"}[5m])) by (service)
* 100

# ── 4. SATURATION — CPU utilization per pod ─────────────────────────────────
sum(rate(container_cpu_usage_seconds_total{namespace="production"}[5m]))
by (pod, namespace)
/
sum(kube_pod_container_resource_limits{resource="cpu", namespace="production"})
by (pod, namespace)
* 100
```

### Essential Kubernetes Queries
```promql
# Pods not running (OOMKilled, CrashLoopBackOff, etc.)
kube_pod_status_phase{phase!="Running", phase!="Succeeded"} == 1

# Deployment replicas desired vs available
kube_deployment_status_replicas_available / kube_deployment_spec_replicas * 100

# Node memory pressure
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# PVC usage
kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes * 100

# Pods near OOM limit
container_memory_working_set_bytes{container!=""}
/ container_spec_memory_limit_bytes{container!=""}
* 100 > 80

# Certificate expiry (cert-manager)
(x509_cert_expiry - time()) / 86400 < 30  # certs expiring in < 30 days
```

---

## 🚨 Alerting

```yaml
# PrometheusRule (kube-prometheus-stack CRD)
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payment-service-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack   # important!
spec:
  groups:
  - name: payment-service
    interval: 30s
    rules:

    # ── Recording Rules (pre-compute expensive queries) ──
    - record: job:payment_error_rate:ratio5m
      expr: |
        sum(rate(http_requests_total{job="payment-service",status=~"5.."}[5m]))
        /
        sum(rate(http_requests_total{job="payment-service"}[5m]))

    # ── Alerting Rules ──
    - alert: PaymentServiceHighErrorRate
      expr: job:payment_error_rate:ratio5m > 0.01   # > 1% errors
      for: 5m                                         # must be true for 5 min
      labels:
        severity: critical
        team: payments
      annotations:
        summary: "Payment service error rate is {{ $value | humanizePercentage }}"
        description: "Payment service in {{ $labels.namespace }} has error rate above 1% for 5 minutes"
        runbook: "https://wiki.company.com/runbooks/payment-service-errors"

    - alert: PaymentServiceHighLatency
      expr: |
        histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{job="payment-service"}[5m])) > 0.5
      for: 3m
      labels:
        severity: warning
      annotations:
        summary: "P99 latency is {{ $value | humanizeDuration }}"

    - alert: PaymentServiceDown
      expr: up{job="payment-service"} == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "Payment service is down — no healthy endpoints"
```

### Alertmanager Configuration
```yaml
# Routes alerts to right team, deduplicates, silences
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'namespace']
  group_wait: 30s       # wait before sending first notification (group more alerts)
  group_interval: 5m    # wait before sending another notification for same group
  repeat_interval: 12h  # re-notify if still firing after 12h
  receiver: 'default'
  routes:
  - match:
      severity: critical
    receiver: pagerduty-critical
  - match:
      team: payments
    receiver: slack-payments
  - match:
      severity: warning
    receiver: slack-ops

receivers:
- name: pagerduty-critical
  pagerduty_configs:
  - service_key: "<pagerduty-integration-key>"

- name: slack-payments
  slack_configs:
  - api_url: 'https://hooks.slack.com/services/...'
    channel: '#payments-alerts'
    title: '{{ .GroupLabels.alertname }}'
    text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'

inhibit_rules:
# Don't fire high-latency alert when service is down
- source_match:
    severity: critical
    alertname: PaymentServiceDown
  target_match:
    severity: warning
    alertname: PaymentServiceHighLatency
  equal: [namespace]
```

---

## 🔍 Prometheus vs Other Monitoring Systems

| | Prometheus | Datadog | CloudWatch | InfluxDB |
|---|---|---|---|---|
| **Cost** | Free | $$$ | $ | Free/$ |
| **Model** | Pull | Push | Push | Push |
| **K8s integration** | Native | Agent needed | CloudWatch agent | Agent needed |
| **PromQL** | ✅ Powerful | DQL (different) | Basic | Flux/InfluxQL |
| **Long retention** | Limited (use Thanos) | Cloud storage | Configurable | Configurable |
| **Alerting** | AlertManager | Built-in | SNS/CloudWatch Alarms | Built-in |
| **Best for** | K8s-native, open source | Enterprise observability | AWS-native workloads | IoT, high cardinality |

## 🛑 Common Pitfalls

**High cardinality labels:** Don't put user IDs, request IDs, or UUIDs in labels. Each unique label combination is a separate time series. 1 million unique user IDs = 1 million time series = Prometheus OOMs.

```go
// WRONG — creates millions of time series
requests.With(prometheus.Labels{"user_id": userID}).Inc()

// RIGHT — use meaningful low-cardinality labels
requests.With(prometheus.Labels{"plan": "enterprise", "region": "us-east"}).Inc()
```

**Missing `rate()` on counters:** Counters only go up. To get "requests per second", you need `rate(counter[5m])` which gives you the per-second rate over the last 5 minutes.

**Wrong retention configuration:** Default is 15 days. For SRE you want 30-90 days. For anything longer, use Thanos.
