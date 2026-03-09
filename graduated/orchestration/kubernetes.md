# ☸️ Kubernetes

> **Maturity:** 🟢 Graduated | **Category:** Container Orchestration
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Google (2014) | **Donated to CNCF:** 2016

---

## 🧠 What Is Kubernetes and Why Does It Exist?

Before Kubernetes, running containers in production meant writing custom shell scripts to start containers, restart crashed ones, route traffic, handle upgrades, and manage scaling. Each company built their own system. Google had been running containers at planetary scale since 2003 using an internal system called Borg — and they open-sourced a redesigned version as Kubernetes.

**The core problem Kubernetes solves:** You have 50 microservices. You have 20 servers. You want those services running, restarting when they crash, scaling when traffic spikes, updating without downtime, and talking to each other. Before K8s you wrote a lot of glue code. With K8s, you describe *what you want* and the system makes it happen and keeps it that way.

**The mental model:** Kubernetes is a **state reconciliation machine**. You tell it "I want 3 replicas of payment-service running". Kubernetes stores that desired state. A control loop continuously compares desired vs actual. If a pod crashes → actual becomes 2 → Kubernetes starts a new one → actual becomes 3 again. This loop never stops. This is called the **reconciliation loop** and it's the foundation of everything.

---

## 🏗️ Architecture — What's Actually Running

```
                    ┌──────────────────────────────────────┐
                    │          CONTROL PLANE               │
                    │  (the "brain" — usually 3 nodes HA)  │
                    │                                      │
  kubectl/API ────► │  API Server  ←→  etcd               │
  Helm/Argo CD      │      │            (all state)        │
                    │  Scheduler  Controller Manager       │
                    │  (where?)   (reconciles everything)  │
                    └──────────────────────────────────────┘
                              │ kubelet talks up
              ┌───────────────┼───────────────┐
              │               │               │
     ┌────────▼───┐  ┌────────▼───┐  ┌────────▼───┐
     │  Worker 1  │  │  Worker 2  │  │  Worker 3  │
     │  kubelet   │  │  kubelet   │  │  kubelet   │
     │  kube-prox │  │  kube-prox │  │  kube-prox │
     │  [pods]    │  │  [pods]    │  │  [pods]    │
     └────────────┘  └────────────┘  └────────────┘
```

### Component Breakdown

**API Server** — The front door. Every command you run goes through it. `kubectl get pods` is an API call. Argo CD syncing is API calls. Kubernetes has no other way to interact with it.

**etcd** — The database. Stores every Kubernetes object (Deployment, Service, ConfigMap, Secret, Pod status). If etcd dies, Kubernetes dies. This is why you back it up and run 3 nodes. Never run etcd on spinning disks — it requires fast fsync.

**Scheduler** — Watches for pods with no node assigned. Calculates which node has enough CPU/memory, matches taints/tolerations, respects affinity rules, and assigns the pod to a node. It never runs the pod — just picks the node.

**Controller Manager** — 40+ controllers running in one process. The Deployment controller watches Deployments and creates/deletes ReplicaSets. The ReplicaSet controller watches ReplicaSets and creates/deletes Pods. The Node controller detects dead nodes. This is what does the actual reconciliation work.

**kubelet** — Runs on every worker node. Watches the API for pods assigned to its node. Tells containerd to pull the image and start the container. Reports pod status back. If kubelet dies, pods on that node don't get restarted.

**kube-proxy** — Runs on every node. Programs iptables or IPVS rules so that traffic to a Service ClusterIP gets load-balanced to the actual pod IPs. (Can be replaced by Cilium's kube-proxy replacement for better performance.)

---

## 🗂️ Core Objects — What Everything Is

### Pod
The smallest deployable unit. One or more containers sharing a network namespace (same IP) and volumes. You almost never create Pods directly — you create Deployments which create ReplicaSets which create Pods.

```yaml
# Direct pod (for debugging only — use Deployment in production)
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod
  namespace: production
spec:
  containers:
  - name: app
    image: registry.company.com/payment-service:v2.1.0
    ports:
    - containerPort: 8080
    resources:
      requests:         # scheduler uses this to find a node
        cpu: "250m"     # 250 millicores = 0.25 CPU
        memory: "256Mi"
      limits:           # kernel kills container if it exceeds this
        cpu: "1000m"
        memory: "512Mi"
    env:
    - name: DB_HOST
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: host
    livenessProbe:      # restart container if this fails
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
    readinessProbe:     # remove from Service endpoints if this fails
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
```

### Deployment
What you use for stateless applications. Manages rolling updates, rollbacks, desired replica count.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: production
  labels:
    app: payment-service
    team: payments
    version: v2.1.0
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # create 1 extra pod before killing old ones
      maxUnavailable: 0     # never kill old pods before new ones are ready
  template:
    metadata:
      labels:
        app: payment-service
        version: v2.1.0
    spec:
      # Spread pods across nodes (prevent all 3 on same node)
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: payment-service
      # Spread across availability zones
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: payment-service
      containers:
      - name: payment-service
        image: registry.company.com/payment-service:v2.1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            cpu: "1"
            memory: "512Mi"
```

### Service
Stable network endpoint for a set of pods. Pods come and go — their IPs change. A Service gives you a stable ClusterIP that load-balances across matching pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
  namespace: production
spec:
  selector:
    app: payment-service  # targets all pods with this label
  ports:
  - protocol: TCP
    port: 80          # port the Service listens on
    targetPort: 8080  # port on the pod
  type: ClusterIP     # internal only (default)
  # type: NodePort    # expose on each node's IP
  # type: LoadBalancer # cloud load balancer (ELB, GLB, etc.)
```

### ConfigMap and Secret
```yaml
# ConfigMap — non-sensitive config
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment-config
  namespace: production
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  PAYMENT_TIMEOUT_SECONDS: "30"
  config.yaml: |
    database:
      pool_size: 10
      timeout: 5s

---
# Secret — sensitive data (base64 encoded, not encrypted by default — use Vault or ESO)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
stringData:             # stringData auto-base64-encodes
  host: "postgres.production.svc.cluster.local"
  password: "super-secret-password"
  connection_string: "postgres://user:super-secret-password@postgres:5432/payments"
```

### StatefulSet
For stateful applications (databases, Kafka, Elasticsearch) where pod identity matters — pods get stable hostnames (pod-0, pod-1, pod-2) and individual PersistentVolumes.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres-headless  # required for stable DNS
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    spec:
      containers:
      - name: postgres
        image: postgres:15
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:           # each pod gets its OWN PVC
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 100Gi
# Results in: postgres-0 with data-postgres-0 PVC
#             postgres-1 with data-postgres-1 PVC
#             postgres-2 with data-postgres-2 PVC
```

### DaemonSet
Runs exactly one pod per node. Used for: node monitoring agents (Prometheus node-exporter), log collectors (Fluentd), network plugins (Cilium), security agents (Falco).

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: falco
  namespace: security
spec:
  selector:
    matchLabels:
      app: falco
  template:
    spec:
      tolerations:
      - key: node-role.kubernetes.io/control-plane   # run on control plane too
        effect: NoSchedule
      hostPID: true
      hostNetwork: true
      containers:
      - name: falco
        image: falcosecurity/falco:latest
        securityContext:
          privileged: true
```

### Namespace
Virtual cluster isolation. Separate teams, environments, or applications. Most resource quotas, RBAC, and network policies are per-namespace.

```bash
kubectl create namespace team-payments
kubectl create namespace team-fraud
kubectl create namespace monitoring
```

### HorizontalPodAutoscaler (HPA)
Automatically scale pods based on CPU, memory, or custom metrics.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-service
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-service
  minReplicas: 3
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageValue: 400Mi
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # wait 5 min before scaling down
      policies:
      - type: Percent
        value: 25
        periodSeconds: 60             # max 25% scale down per minute
```

---

## 🔧 Essential kubectl Commands for DevOps/SRE

```bash
# ─── DAILY OPERATIONS ───
kubectl get pods -n production                            # list pods
kubectl get pods -n production -o wide                    # show node + IP
kubectl get pods -n production --watch                    # live updates
kubectl describe pod payment-service-7d4b9-xk2p -n prod  # full details + events
kubectl logs payment-service-7d4b9-xk2p -n prod          # current logs
kubectl logs payment-service-7d4b9-xk2p -n prod -f       # follow logs
kubectl logs payment-service-7d4b9-xk2p -n prod --previous  # logs from crashed container
kubectl exec -it payment-service-7d4b9-xk2p -n prod -- bash  # shell into pod

# ─── DEPLOYMENTS ───
kubectl rollout status deployment/payment-service -n prod  # watch rollout
kubectl rollout history deployment/payment-service -n prod # see revisions
kubectl rollout undo deployment/payment-service -n prod    # rollback!
kubectl set image deployment/payment-service \
  payment-service=registry.company.com/payment-service:v2.2.0 -n prod

# ─── DEBUGGING ───
kubectl get events -n production --sort-by='.lastTimestamp' | tail -20
kubectl top pods -n production                  # CPU/memory usage
kubectl top nodes                               # node CPU/memory
kubectl get endpoints payment-service -n prod   # what IPs is the service routing to?
kubectl run debug --rm -it --image=busybox -- sh  # temp debug pod

# ─── RESOURCE MANAGEMENT ───
kubectl apply -f deployment.yaml                # create or update
kubectl delete -f deployment.yaml               # delete all in file
kubectl diff -f deployment.yaml                 # see what would change
kubectl get all -n production                   # all resources
kubectl api-resources                           # list all CRD types

# ─── NODE OPERATIONS ───
kubectl cordon node-3             # stop scheduling new pods to node
kubectl drain node-3 --ignore-daemonsets --delete-emptydir-data  # evict pods (for maintenance)
kubectl uncordon node-3           # re-enable scheduling

# ─── COPY FILES TO/FROM PODS ───
kubectl cp /local/path pod-name:/container/path -n namespace
kubectl cp pod-name:/container/path /local/path -n namespace
```

---

## 📊 SRE Runbooks

### Pod CrashLoopBackOff
```bash
# 1. What's the error?
kubectl describe pod <pod-name> -n <ns>          # look at Events section
kubectl logs <pod-name> -n <ns> --previous       # logs from the crashed container

# 2. Common causes:
# - Application error at startup → fix app code or config
# - OOMKilled → increase memory limits
# - Wrong image tag → fix image reference
# - Missing secrets/configmaps → kubectl get secret/configmap
# - Failed readiness probe → check probe config and app health endpoint

# 3. OOMKilled? Check:
kubectl describe pod <pod-name> | grep -A5 "Last State"
# If Reason: OOMKilled → increase memory limit

# 4. Quick fix: scale down + up to restart
kubectl rollout restart deployment/<name> -n <ns>
```

### Node Not Ready
```bash
# 1. Check node status
kubectl describe node <node-name>   # look at Conditions and Events

# 2. SSH to node and check
systemctl status kubelet            # is kubelet running?
journalctl -u kubelet -f            # kubelet logs
df -h /var/lib/kubelet              # disk full?
free -m                             # OOM on node?

# 3. Check containerd
systemctl status containerd
crictl ps                           # containers still running?

# 4. Cordon and drain before fixing
kubectl cordon <node-name>
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

### Service Not Routing Traffic
```bash
# 1. Check endpoints (is there anything to route to?)
kubectl get endpoints <service-name> -n <ns>
# Empty endpoints? → pods are not matching the service selector or not Ready

# 2. Check pod labels match service selector
kubectl get pod -l app=payment-service -n production

# 3. Test from inside the cluster
kubectl run test --rm -it --image=busybox -- wget -qO- payment-service.production.svc.cluster.local

# 4. Check DNS resolution
kubectl run test --rm -it --image=busybox -- nslookup payment-service.production.svc.cluster.local
```

---

## 🚦 Production Checklist

Every production deployment should have:

- [ ] **Resource requests AND limits** — without requests, scheduler can't place pods; without limits, one pod can starve others
- [ ] **Liveness probe** — restarts hung containers
- [ ] **Readiness probe** — prevents sending traffic to unready pods
- [ ] **PodDisruptionBudget** — prevents all pods being evicted at once
- [ ] **topologySpreadConstraints** — spread pods across nodes/zones
- [ ] **Non-root container** — `runAsNonRoot: true`
- [ ] **Read-only filesystem** — `readOnlyRootFilesystem: true` where possible
- [ ] **Image tag pinned** — never use `:latest`
- [ ] **HPA configured** — auto-scale on load

```yaml
# PodDisruptionBudget — ensures at least 2 pods always available during disruptions
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-service-pdb
  namespace: production
spec:
  minAvailable: 2        # or use maxUnavailable: 1
  selector:
    matchLabels:
      app: payment-service
```

---

## 🤔 Common Misconceptions

| Misconception | Reality |
|---|---|
| "Kubernetes solves all my problems" | K8s is infrastructure plumbing — you still need monitoring, logging, security, GitOps |
| "More replicas = more reliability" | Without PodDisruptionBudget and spread constraints, 10 replicas on one node = same single point of failure |
| "Kubernetes is only for microservices" | Monoliths run great on K8s too — benefits are mostly operational |
| "I need Kubernetes for my team of 5" | For small teams, it adds operational overhead before it provides value |
| "Pods are pets" | Pods are cattle — they will be killed, rescheduled, restarted. Design for it. |
