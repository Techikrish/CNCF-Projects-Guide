# 💰 OpenCost

> **Maturity:** 🟡 Incubating | **Category:** Kubernetes Cost Monitoring
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Kubecost

---

## 🧠 What Is OpenCost?

Kubernetes doesn't tell you what anything costs. Your cloud bill shows "EC2: $50,000/month" but doesn't tell you that team-payments runs $15k, team-fraud runs $20k, and team-legacy is burning $15k on unused compute.

OpenCost gives you **per-namespace, per-deployment, per-pod cost visibility** by correlating Kubernetes resource allocation (requests, limits) with real cloud pricing.

---

## 🔧 Installation

```bash
helm repo add opencost https://opencost.github.io/opencost-helm-chart
helm install opencost opencost/opencost \
  --namespace opencost \
  --create-namespace \
  --set opencost.metrics.serviceMonitor.enabled=true  # scrape with Prometheus

# Access UI
kubectl port-forward svc/opencost -n opencost 9090:9090
```

---

## 🔧 Key Reports

```bash
# REST API queries
# Cost by namespace (last 7 days)
curl "http://localhost:9090/model/allocation?window=7d&aggregate=namespace&accumulate=false"

# Cost by deployment
curl "http://localhost:9090/model/allocation?window=1d&aggregate=deployment"

# Cost by team label
curl "http://localhost:9090/model/allocation?window=1d&aggregate=label:team"
```

---

## 📊 Prometheus Metrics

```promql
# Total daily spend by namespace
sum(opencost_cluster_management_cost_total) by (namespace)

# Monthly projected cost per deployment
sum(opencost_deployment_monthly_cost) by (deployment, namespace)

# Efficiency: how much is actually used vs reserved
# (low efficiency = paying for resources not used)
sum(container_cpu_usage_seconds_total) / sum(kube_pod_container_resource_requests{resource="cpu"}) by (namespace)
```

---

## 🔧 AWS/GCP/Azure Integration

```yaml
# values.yaml — configure cloud pricing
opencost:
  cloudCost:
    enabled: true
    aws:
      accessKeyID: ""          # or use IRSA
      secretAccessKey: ""
      spotDataBucket: "company-spot-data"
      spotDataRegion: "us-east-1"
      projectID: "123456789"
```
