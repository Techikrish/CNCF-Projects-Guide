# 💥 Chaos Mesh

> **Maturity:** 🟡 Incubating | **Category:** Chaos Engineering
> **Language:** Go | **License:** Apache 2.0 | **Created by:** PingCAP (2019)

---

## 🧠 What Is Chaos Engineering?

**Murphy's Law for distributed systems:** anything that can go wrong, will go wrong in production. Chaos engineering is the practice of **deliberately injecting failures in a controlled way** to discover system weaknesses before they cause incidents.

Netflix's Chaos Monkey famously killed random production instances. Chaos Mesh gives you that capability (plus much more) as a Kubernetes-native tool with a UI.

---

## 🔧 Installation

```bash
helm repo add chaos-mesh https://charts.chaos-mesh.org
helm install chaos-mesh chaos-mesh/chaos-mesh \
  --namespace chaos-testing \
  --create-namespace
```

---

## 🔧 Chaos Experiments

### Kill a Pod Randomly

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: kill-payment-pod
  namespace: production
spec:
  action: pod-kill        # pod-kill: kills the pod; pod-failure: keeps it running but breaks it
  mode: one               # one random pod
  selector:
    namespaces: [production]
    labelSelectors:
      app: payment-service
  # No scheduler = run once
  # scheduler:
  #   cron: "@every 30m"  # run every 30 minutes
```

### Inject Network Latency

```yaml
# Add 200ms latency + 50ms jitter to all traffic from payment-service to database
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: payment-to-db-latency
  namespace: production
spec:
  action: delay
  mode: all
  selector:
    namespaces: [production]
    labelSelectors:
      app: payment-service
  delay:
    latency: "200ms"
    correlation: "25"    # 25% correlation between packets
    jitter: "50ms"
  direction: to
  target:
    selector:
      namespaces: [databases]
      labelSelectors:
        app: postgres
  duration: "5m"         # run for 5 minutes then stop
```

### Simulate Node CPU Stress

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: cpu-stress-node
  namespace: production
spec:
  mode: one
  selector:
    namespaces: [production]
    labelSelectors:
      app: payment-service
  stressors:
    cpu:
      workers: 4         # 4 CPU stressor threads
      load: 80           # 80% CPU load
    memory:
      workers: 4
      size: "256MB"      # consume 256MB additional memory
  duration: "2m"
```

### Network Partition (Split Brain Simulation)

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: partition-test
  namespace: production
spec:
  action: partition       # completely block all traffic
  mode: all
  selector:
    namespaces: [production]
    labelSelectors:
      app: payment-service
  direction: both
  target:
    selector:
      namespaces: [production]
      labelSelectors:
        app: fraud-service
  duration: "1m"
```

---

## 🔧 Chaos Workflows — Automated Game Days

```yaml
# Run a complete game day scenario automatically
apiVersion: chaos-mesh.org/v1alpha1
kind: Workflow
metadata:
  name: game-day-payment
  namespace: chaos-testing
spec:
  entry: game-day-sequence
  templates:
  - name: game-day-sequence
    templateType: Serial    # run steps in order
    children:
    - inject-latency
    - wait-and-observe
    - kill-one-pod
    - wait-and-observe
    - network-partition

  - name: inject-latency
    templateType: NetworkChaos
    networkChaos:
      action: delay
      mode: all
      selector:
        namespaces: [production]
        labelSelectors:
          app: payment-service
      delay:
        latency: "300ms"
      duration: "3m"

  - name: wait-and-observe
    templateType: Suspend
    deadline: 2m    # wait 2 minutes (time to observe metrics)
```
