# 📈 KEDA

> **Maturity:** 🟢 Graduated | **Category:** Event-Driven Autoscaling
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Microsoft + Red Hat (2019)

---

## 🧠 What Is KEDA and Why Does It Exist?

Kubernetes' built-in autoscaler (HPA) can only scale based on CPU and memory. This works for web servers. But for **queue consumers and event processors**, CPU tells you nothing about backlog — a consumer can be idle (0% CPU) while a queue has 100,000 messages waiting.

**KEDA (Kubernetes Event-Driven Autoscaling)** fills this gap. It extends HPA to scale pods based on the actual depth of **any queue, stream, or event source** — Kafka lag, SQS queue depth, Redis list length, Prometheus metrics, Datadog metrics, and 60+ more sources.

The killer feature: **scale to zero**. When the queue is empty, KEDA can reduce pods to 0. When messages arrive, it scales from 0 to N pods in seconds. This is huge for cost savings — batch processors and queue workers that sit idle most of the day no longer burn compute when there's no work.

---

## 🏗️ How KEDA Works

```
External Event Source (Kafka, SQS, Redis, etc.)
         │
         │  KEDA Metrics Adapter polls the source
         ▼
    KEDA ScaledObject CRD
         │  reports metric to Kubernetes HPA
         ▼
   Kubernetes HPA
         │  scales based on metric
         ▼
Your Deployment/StatefulSet
  0 → 1 → 5 → 50 pods (scales up as queue fills)
  50 → 5 → 1 → 0 pods (scales down as queue drains)
```

KEDA installs two components:
1. **KEDA Operator** — manages ScaledObjects, sets up HPA
2. **KEDA Metrics Server** — pulls metrics from external sources, exposes to HPA

---

## 🔧 Installation

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda \
  --namespace keda \
  --create-namespace
```

---

## 🔧 ScaledObject Examples

### Scale on Kafka Consumer Lag

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: payment-processor
  namespace: production
spec:
  scaleTargetRef:
    name: payment-processor        # the Deployment to scale
  pollingInterval: 15              # check every 15 seconds
  cooldownPeriod: 60               # wait 60s after scale-down before scaling again
  minReplicaCount: 0               # scale to zero when queue empty
  maxReplicaCount: 100
  advanced:
    restoreToOriginalReplicaCount: true    # restore to 1 after cooldown (not 0)
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 120  # don't scale down until stable for 2 min
  triggers:
  - type: kafka
    metadata:
      bootstrapServers: kafka.messaging.svc:9092
      consumerGroup: payment-consumers
      topic: payment-events
      lagThreshold: "50"           # 1 pod per 50 messages of lag
      activationLagThreshold: "5"  # only start scaling when lag > 5 (avoids flapping)
      offsetResetPolicy: latest
    authenticationRef:
      name: kafka-auth             # TLS/SASL credentials

---
# Credentials for Kafka (TLS)
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: kafka-auth
  namespace: production
spec:
  secretTargetRef:
  - parameter: sasl
    name: kafka-credentials
    key: sasl-mechanism
  - parameter: username
    name: kafka-credentials
    key: username
  - parameter: password
    name: kafka-credentials
    key: password
  - parameter: tls
    name: kafka-credentials
    key: tls
```

### Scale on AWS SQS Queue Depth

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-processor
  namespace: production
spec:
  scaleTargetRef:
    name: order-processor
  minReplicaCount: 0
  maxReplicaCount: 50
  triggers:
  - type: aws-sqs-queue
    metadata:
      queueURL: https://sqs.us-east-1.amazonaws.com/123456789/order-queue
      queueLength: "10"            # 1 pod per 10 messages in queue
      awsRegion: us-east-1
    authenticationRef:
      name: aws-credentials

---
# IAM Role via IRSA (AWS recommended — no static credentials)
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: aws-credentials
spec:
  podIdentity:
    provider: aws    # uses pod's IAM role via service account annotation
```

### Scale on Redis List Length

```yaml
triggers:
- type: redis
  metadata:
    address: redis.cache.svc:6379
    listName: job-queue
    listLength: "5"                # 1 pod per 5 items in list
    databaseIndex: "0"
  authenticationRef:
    name: redis-auth
```

### Scale on Prometheus Metric

```yaml
# Scale based on any Prometheus query — most flexible scaler
triggers:
- type: prometheus
  metadata:
    serverAddress: http://kube-prometheus-stack-prometheus.monitoring.svc:9090
    metricName: payment_queue_depth
    threshold: "10"                # scale to N pods where N = metric / threshold
    query: |
      payment_queue_depth{namespace="production"}
    activationThreshold: "5"       # only start scaling when metric > 5
```

### Scale on Cron Schedule (Business Hours)

```yaml
# Scale up during business hours, down overnight
triggers:
- type: cron
  metadata:
    timezone: Asia/Kolkata
    start: "30 8 * * 1-5"         # 8:30 AM Mon-Fri IST
    end: "30 20 * * 1-5"          # 8:30 PM Mon-Fri IST
    desiredReplicas: "20"          # run 20 pods during business hours
```

### Scale on Azure Service Bus

```yaml
triggers:
- type: azure-servicebus
  metadata:
    queueName: invoice-processing
    namespace: company-servicebus
    messageCount: "5"             # 1 pod per 5 messages
  authenticationRef:
    name: azure-sb-auth
```

---

## 🔧 ScaledJob — Scale Kubernetes Jobs (Not Just Deployments)

For batch workloads that should complete and exit (not long-running services):

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledJob
metadata:
  name: ml-inference-job
  namespace: production
spec:
  jobTargetRef:
    template:
      spec:
        containers:
        - name: ml-worker
          image: registry.company.com/ml-worker:latest
          resources:
            limits:
              nvidia.com/gpu: "1"
        restartPolicy: Never
  pollingInterval: 30
  maxReplicaCount: 10
  triggers:
  - type: aws-sqs-queue
    metadata:
      queueURL: https://sqs.us-east-1.amazonaws.com/123/ml-jobs
      queueLength: "1"             # 1 job per message (process each independently)
      awsRegion: us-east-1
```

---

## 📊 Monitoring KEDA

```bash
# Check ScaledObject status
kubectl get scaledobject -n production
kubectl describe scaledobject payment-processor -n production

# See current replica count and metric value
kubectl get hpa -n production    # KEDA creates an HPA — check it here

# KEDA metrics
# keda_scaler_metrics_value — current value from the external source
# keda_scaler_active — whether KEDA is actively scaling
# keda_scaled_object_paused — whether a ScaledObject is paused
```

---

## 💡 KEDA vs HPA vs Knative

| | HPA (built-in) | KEDA | Knative Serving |
|---|---|---|---|
| **Scale to zero** | ❌ Min 1 | ✅ | ✅ |
| **Queue-based** | ❌ | ✅ 60+ sources | ❌ (HTTP only) |
| **HTTP-based** | CPU/memory | Via Prometheus | ✅ Native |
| **Job scaling** | ❌ | ✅ ScaledJob | ❌ |
| **Batch processing** | ❌ | ✅ | ❌ |
| **Best for** | Web services with CPU metrics | Queue/event consumers | HTTP scale-to-zero |

**Use KEDA if:** Any of your workloads consume queues, process events, or need to scale based on external systems. For anything consuming Kafka, SQS, RabbitMQ, Redis — KEDA is non-negotiable.
