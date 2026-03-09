# 🌌 Thanos

> **Maturity:** 🟡 Incubating | **Category:** Long-Term Prometheus Storage
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Improbable (2018)

---

## 🧠 What Is Thanos and Why Does Prometheus Need It?

**Prometheus has two problems at scale:**

1. **Single point of failure:** One Prometheus instance. If it goes down, no metrics, no alerts. Most teams run 2 Prometheus instances scraping the same targets, but now you have duplicate data and can't query both at once.

2. **Limited retention:** Prometheus stores data locally on disk. At scale (10,000+ series, 15-second scrape intervals), 6 months of data easily requires terabytes of disk. Local disk is expensive. Object storage (S3, GCS) is 10x cheaper.

**Thanos solves both.** It adds a sidecar to your existing Prometheus pods that ships data to object storage. A Thanos Query component provides a unified view across multiple Prometheus instances. You get: global view, high availability, unlimited cheap retention, and no changes to your existing Prometheus.

---

## 🏗️ Architecture

```
                    Global Query Layer
┌──────────────────────────────────────────────────────────────────────┐
│                         Thanos Query                                  │
│  (accepts PromQL, fans out to all stores, deduplicates results)       │
└──────────────────────────────────────────────────────────────────────┘
          │                  │                    │
          ▼                  ▼                    ▼
   Cluster A            Cluster B          Object Storage
   ┌────────────┐       ┌────────────┐     ┌──────────────┐
   │ Prometheus │       │ Prometheus │     │   S3/GCS     │
   │  + Sidecar │       │  + Sidecar │     │  (all data   │
   │            │       │            │     │  > 2 hours)  │
   └────────────┘       └────────────┘     └──────────────┘
         │ ships TSDB blocks                     ▲
         └───────────────────────────────────────┘
               uploads every 2 hours

   Thanos Store Gateway: serves queries against S3 blocks
   Thanos Compactor: compacts + downsamples old data in S3
   Thanos Ruler: global alerting across all clusters
```

---

## 🔧 Installation via kube-prometheus-stack + Thanos

The easiest path is enabling Thanos sidecar in kube-prometheus-stack:

```yaml
# values.yaml for kube-prometheus-stack
prometheus:
  prometheusSpec:
    # Enable Thanos sidecar
    thanos:
      image: quay.io/thanos/thanos:v0.32.0
      objectStorageConfig:
        existingSecret:
          name: thanos-objstore-config
          key: objstore.yml

    # Reduce local retention (Thanos has long-term in S3)
    retention: 2d
    retentionSize: "10GB"

    externalLabels:
      cluster: production-us-east-1    # CRITICAL: unique per cluster for dedup
      region: us-east-1
      environment: production
```

```yaml
# Secret: S3 configuration for Thanos
apiVersion: v1
kind: Secret
metadata:
  name: thanos-objstore-config
  namespace: monitoring
stringData:
  objstore.yml: |
    type: S3
    config:
      bucket: company-thanos-metrics
      endpoint: s3.us-east-1.amazonaws.com
      region: us-east-1
      # Uses pod IAM role via IRSA — no static credentials needed
      # OR with credentials:
      # access_key: AKIAIOSFODNN7EXAMPLE
      # secret_key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

```bash
# Install Thanos components
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install thanos bitnami/thanos \
  --namespace monitoring \
  --set query.enabled=true \
  --set queryFrontend.enabled=true \
  --set storegateway.enabled=true \
  --set compactor.enabled=true \
  --set ruler.enabled=false \              # use Prometheus Ruler for simplicity
  --set existingObjstoreSecret=thanos-objstore-config \
  --set query.stores[0]=dnssrv+_grpc._tcp.kube-prometheus-stack-thanos-discovery.monitoring.svc.cluster.local
```

---

## 🔧 Querying Thanos

Thanos Query accepts standard PromQL. Point Grafana at Thanos Query instead of Prometheus:

```bash
# Port-forward Thanos Query UI
kubectl port-forward svc/thanos-query 9090:9090 -n monitoring

# Point Grafana at Thanos (Prometheus data source)
# URL: http://thanos-query.monitoring.svc:9090
```

**Deduplication:** When you have 2 Prometheus instances scraping the same targets:
```promql
# Add dedup=true in Thanos Query to deduplicate
# In PromQL: this is automatic when querying via Thanos Query

# Query data from 1 year ago (it's in S3 now, served by Store Gateway)
http_requests_total[365d]  # works! Prometheus alone would OOM on this
```

---

## 🔧 Thanos Ruler — Global Alerting

Alert on queries that span multiple clusters:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ThanosRuler
metadata:
  name: global-alerts
  namespace: monitoring
spec:
  image: quay.io/thanos/thanos:v0.32.0
  queryConfig:
    key: query.yaml
    name: thanos-ruler-query-config
  ruleSelector:
    matchLabels:
      role: thanos-global-alert
  alertmanagersConfig:
    key: alertmanager.yaml
    name: thanos-ruler-alertmanager-config

---
# Global rule: alert if any cluster has high error rate
# (one alert covers all clusters)
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: global-error-rate
  labels:
    role: thanos-global-alert
spec:
  groups:
  - name: global
    rules:
    - alert: GlobalHighErrorRate
      expr: |
        sum by (cluster, service) (
          rate(http_requests_total{status=~"5.."}[5m])
        )
        /
        sum by (cluster, service) (
          rate(http_requests_total[5m])
        ) > 0.01
      for: 5m
      annotations:
        summary: "High error rate in cluster {{ $labels.cluster }}, service {{ $labels.service }}"
```

---

## 💡 Thanos Compaction and Downsampling

Thanos Compactor runs in the background to:
1. **Compact** multiple small 2-hour blocks into larger blocks (faster queries)
2. **Downsample** old data: after 40 days, keep 5-minute resolution; after 1 year, keep 1-hour resolution

```yaml
# Compactor configuration (in bitnami/thanos chart values)
compactor:
  retentionResolutionRaw: 30d      # keep raw 15s data for 30 days
  retentionResolution5m: 90d       # keep 5m downsampled for 90 days
  retentionResolution1h: 1y        # keep 1h downsampled for 1 year
```

This saves massive amounts of storage — a year of data that would be 10TB at raw resolution might be 100GB at 1-hour resolution.
