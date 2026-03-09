# 🔗 Linkerd

> **Maturity:** 🟢 Graduated | **Category:** Service Mesh
> **Language:** Rust (proxy) + Go (control plane) | **License:** Apache 2.0 | **Created by:** Buoyant

---

## 🧠 What Is Linkerd?

Linkerd is the **simplest, lightest service mesh** for Kubernetes. It injects a Rust-based micro-proxy sidecar into pods that handles: mTLS (mutual TLS encryption), load balancing, retries, timeouts, observability metrics — without changing your application code.

Compared to Istio: Linkerd prioritizes **simplicity and low overhead** over feature breadth. The Linkerd proxy uses ~10MB memory vs Envoy's ~50MB. Configuration is minimal. It works out of the box without understanding VirtualServices, DestinationRules, and Gateways.

---

## 🔧 Installation

```bash
# Install linkerd CLI
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
export PATH=$PATH:$HOME/.linkerd2/bin

# Validate cluster is ready
linkerd check --pre

# Install Linkerd
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Verify
linkerd check

# Enable sidecar injection for your namespace
kubectl annotate namespace production linkerd.io/inject=enabled

# Inject into existing deployments
kubectl get deploy -n production -o yaml | linkerd inject - | kubectl apply -f -
```

---

## 🔧 What You Get Automatically

After injection, every pod gets mTLS automatically — zero config. You also get:

```bash
# Real-time traffic stats per service
linkerd stat deployments -n production
# Shows: SUCCESS RATE, RPS, P50 LATENCY, P99 LATENCY for each deployment

# Live traffic tap — watch actual requests
linkerd tap deployment/payment-service -n production
# Shows: req id=0:1 proxy=in src=10.0.0.5:45678 dst=payment-service:8080 :method=POST :path=/payments

# Top — sorted by traffic
linkerd top deployment/payment-service -n production

# Routes — per-route metrics
linkerd routes deployment/payment-service -n production
```

---

## 🔧 Traffic Management

```yaml
# ServiceProfile: per-route config (retries, timeouts, metrics)
apiVersion: linkerd.io/v1alpha2
kind: ServiceProfile
metadata:
  name: payment-service.production.svc.cluster.local
  namespace: production
spec:
  routes:
  - name: POST /payments
    condition:
      method: POST
      pathRegex: /payments
    responseClasses:
    - condition:
        status:
          min: 500
          max: 599
      isFailure: true
    timeout: 30s       # per-route timeout
    isRetryable: false # don't retry POST (not idempotent)

  - name: GET /payments/{id}
    condition:
      method: GET
      pathRegex: /payments/[0-9]+
    isRetryable: true  # GET is idempotent — safe to retry
    timeout: 10s
```

---

## 🔒 mTLS Verification

```bash
# Verify all connections are mTLS encrypted
linkerd check --proxy

# Check if a specific connection is secured
linkerd tap deployment/frontend -n production \
  --to deployment/payment-service \
  | grep tls
# tls=true confirms the connection is encrypted
```

---

## 🔍 Linkerd vs Istio — Simple Comparison

| | Linkerd | Istio |
|---|---|---|
| **Proxy memory** | ~10MB per pod | ~50MB per pod |
| **Install complexity** | Simple | Complex |
| **Learning curve** | Low | High |
| **L7 routing (canary, etc.)** | Basic | Full-featured |
| **WASM extensions** | ❌ | ✅ |
| **Multi-cluster** | ✅ | ✅ |
| **Best for** | "I need mTLS and observability, simply" | "I need advanced traffic control" |
