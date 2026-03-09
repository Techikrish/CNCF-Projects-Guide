# 🚀 DevOps Starter Stack — What to Install First

> If you're setting up a new Kubernetes cluster for a production workload, install these in order. Every item explains WHY before HOW.

---

## Phase 1: Foundation (Install Before Anything Else)

### 1. Helm — Package Manager
You'll use this to install everything else.
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```
→ See [Helm guide](../graduated/cicd/helm.md)

### 2. cert-manager — TLS Automation
Install this before any ingress. Other tools (Istio, Argo CD) need TLS to work properly.
```bash
helm install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true
```
→ See [cert-manager guide](../graduated/security/cert-manager.md)

### 3. Cilium — CNI (if not pre-installed)
If your cloud provider doesn't give you Cilium by default, install it. It replaces kube-proxy and gives you L7 network policy.
```bash
helm install cilium cilium/cilium --namespace kube-system --set kubeProxyReplacement=true
```
→ See [Cilium guide](../graduated/networking/cilium.md)

---

## Phase 2: GitOps (Deploy Everything Else With Git)

### 4. Argo CD — GitOps Controller
After this, you never `kubectl apply` in production again.
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
Create an Application for each of the following phases.
→ See [Argo CD guide](../graduated/cicd/argo.md)

---

## Phase 3: Observability (Know What's Happening)

### 5. kube-prometheus-stack — Metrics + Alerting + Grafana
The all-in-one observability package. Prometheus + AlertManager + Grafana + pre-built dashboards.
```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace --values prometheus-values.yaml
```
→ See [Prometheus guide](../graduated/observability/prometheus.md)

### 6. OpenTelemetry Operator + Collector — Unified Observability
Add traces and structured logs. Install OTel Operator and deploy a Collector DaemonSet.
→ See [OpenTelemetry guide](../incubating/observability/opentelemetry.md)

### 7. Jaeger — Distributed Tracing UI
Where you visualize your traces.
```bash
helm install jaeger jaegertracing/jaeger --namespace observability --create-namespace
```
→ See [Jaeger guide](../graduated/observability/jaeger.md)

---

## Phase 4: Security (Lock It Down)

### 8. Falco — Runtime Security
Detects attacks as they happen — shell in containers, sensitive file reads.
```bash
helm install falco falcosecurity/falco --namespace falco --create-namespace --set driver.kind=ebpf --set falcosidekick.enabled=true
```
→ See [Falco guide](../graduated/security/falco.md)

### 9. Kyverno — Policy Enforcement
Block non-compliant deployments — no root containers, resource limits required, images from approved registry.
```bash
helm install kyverno kyverno/kyverno --namespace kyverno --create-namespace
```
→ See [Kyverno guide](../incubating/security/kyverno.md)

### 10. External Secrets Operator — Sync Secrets From Vault/AWS
Never store secrets in Git or ConfigMaps.
```bash
helm install external-secrets external-secrets/external-secrets --namespace external-secrets --create-namespace
```
→ See [External Secrets guide](../sandbox/external-secrets.md)

---

## Phase 5: Developer Experience (Empower Your Teams)

### 11. KEDA — Event-Driven Autoscaling
If any service consumes queues or events, KEDA enables scale-to-zero and queue-depth-based scaling.
```bash
helm install keda kedacore/keda --namespace keda --create-namespace
```
→ See [KEDA guide](../graduated/serverless/keda.md)

### 12. Argo Rollouts — Safe Deployments
Canary and blue-green deployments with automatic metric-based promotion/rollback.
```bash
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```
→ See [Argo Rollouts guide](../graduated/cicd/argo.md#part-2-argo-rollouts)

### 13. Backstage — Internal Developer Platform
When your team exceeds ~30 engineers and you have more than ~20 services.
→ See [Backstage guide](../incubating/developer/backstage.md)

---

## The Minimum Viable Stack (5 Tools)

If you can only install 5 things, install these:

| # | Tool | Why |
|---|---|---|
| 1 | Helm | To install everything else |
| 2 | kube-prometheus-stack | Without metrics, you're flying blind |
| 3 | cert-manager | TLS everywhere, automated |
| 4 | Argo CD | GitOps for everything |
| 5 | Falco | Know when you're being attacked |

---

## Decision: Do I Need a Service Mesh?

| Your situation | Recommendation |
|---|---|
| < 20 services, no compliance requirement for encryption | **Skip** — use Kubernetes NetworkPolicy + cert-manager |
| Need mTLS + observability, want it simple | **Linkerd** |
| Need mTLS + advanced traffic control (canary, A/B) | **Istio** |
| Already using Cilium as CNI | **Cilium Service Mesh** (no sidecars) |
