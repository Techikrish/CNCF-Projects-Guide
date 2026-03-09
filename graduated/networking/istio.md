# 🌊 Istio

> **Maturity:** 🟢 Graduated | **Category:** Service Mesh
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Google + IBM + Lyft (2017)

---

## 🧠 What Is a Service Mesh and Why Does Istio Exist?

You have 50 microservices. Each needs to:
- Encrypt all traffic between services (mTLS) for security compliance
- Retry failed requests to handle transient failures
- Apply circuit breakers to stop cascading failures
- Load-balance traffic between pod instances intelligently
- Collect metrics and traces for every service call
- Apply authorization policies ("payment-service can call database, but frontend cannot")

The naive approach: implement all of this in every service's code, in every language your teams use. That's 50 services × 7 features = lots of duplicated, inconsistent logic.

**The service mesh approach:** Move all of this into a **sidecar proxy** (Envoy) injected alongside every pod. The proxy handles all network traffic for the pod — the app code just makes plain HTTP/gRPC calls, and the mesh handles everything else transparently.

---

## 🏗️ Architecture

```
Pod A                              Pod B
┌──────────────────┐               ┌──────────────────┐
│  App Container   │               │  App Container   │
│  (calls B:8080)  │               │  (receives req)  │
│         │        │               │        │         │
│         ▼        │               │        ▼         │
│  Envoy Sidecar   │─── mTLS ────► │  Envoy Sidecar   │
│  (port 15001)    │               │  (port 15001)    │
└──────────────────┘               └──────────────────┘
         │                                  │
         └──── reports to ───────────────── ┘
                        │
                 Istiod (Control Plane)
                   ├── Pilot (config push to sidecars)
                   ├── Citadel (certificate authority — mTLS certs)
                   └── Galley (config validation)
```

Istiod pushes configuration to every Envoy sidecar. When you create a VirtualService, Istiod distributes the routing rules to all relevant Envoy instances within seconds.

---

## 🔧 Installation

```bash
# Download istioctl
curl -L https://istio.io/downloadIstio | sh -
export PATH=$PATH:$PWD/istio-1.20.0/bin

# Install Istio (production profile)
istioctl install --set profile=default -y

# Or via Helm for GitOps
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm install istio-base istio/base -n istio-system --create-namespace
helm install istiod istio/istiod -n istio-system --wait
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace

# Enable sidecar injection for your namespace
kubectl label namespace production istio-injection=enabled

# Verify: your next pod deployment will have 2 containers (app + envoy)
kubectl get pods -n production  # should show 2/2 READY
```

---

## 🔧 Traffic Management

### VirtualService — Routing Rules

```yaml
# Canary: route 90% to v1, 10% to v2
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: payment-service
  namespace: production
spec:
  hosts:
  - payment-service           # applies to all traffic to this hostname
  http:
  - match:
    - headers:
        x-canary:
          exact: "true"       # header-based routing: testers get v2
    route:
    - destination:
        host: payment-service
        subset: v2
  - route:                    # everyone else
    - destination:
        host: payment-service
        subset: v1
      weight: 90
    - destination:
        host: payment-service
        subset: v2
      weight: 10
    timeout: 30s              # request timeout
    retries:
      attempts: 3
      perTryTimeout: 10s
      retryOn: 5xx,gateway-error,retriable-4xx

---
# DestinationRule — defines subsets (v1, v2) by pod labels
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: payment-service
  namespace: production
spec:
  host: payment-service
  trafficPolicy:
    connectionPool:
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    outlierDetection:           # circuit breaker
      consecutive5xxErrors: 5   # eject pod after 5 consecutive errors
      interval: 5s
      baseEjectionTime: 30s
      maxEjectionPercent: 50    # never eject more than 50% of pods
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

### Ingress with TLS (Istio Gateway)

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: production-gateway
  namespace: istio-ingress
spec:
  selector:
    istio: ingress
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: api-company-com-tls   # K8s Secret with cert (from cert-manager)
    hosts:
    - api.company.com

---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: api-gateway
spec:
  hosts:
  - api.company.com
  gateways:
  - istio-ingress/production-gateway
  http:
  - match:
    - uri:
        prefix: /payments
    route:
    - destination:
        host: payment-service.production.svc.cluster.local
        port:
          number: 80
```

---

## 🔒 Security: mTLS and Authorization Policies

```yaml
# Enforce strict mTLS cluster-wide — all service-to-service traffic is encrypted
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system        # mesh-wide policy
spec:
  mtls:
    mode: STRICT                 # reject all non-mTLS traffic

---
# Authorization: payment-service can only be called by api-gateway and fraud-service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: payment-service-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: payment-service
  action: ALLOW
  rules:
  - from:
    - source:
        principals:              # Istio service identity (from mTLS cert)
        - "cluster.local/ns/production/sa/api-gateway"
        - "cluster.local/ns/production/sa/fraud-service"
    to:
    - operation:
        methods: [GET, POST]
        paths: [/api/v1/*]
```

---

## 📊 Observability (Built Into the Mesh)

Istio automatically generates metrics, traces, and access logs for every service — without any code changes:

```bash
# Install observability addons
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/grafana.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/jaeger.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/kiali.yaml  # service graph UI

# Kiali: service topology graph, shows traffic flow, error rates
kubectl port-forward svc/kiali -n istio-system 20001:20001
# Visit localhost:20001

# Key Istio metrics in Prometheus:
# istio_requests_total              — total requests by source/dest/method/status
# istio_request_duration_milliseconds — latency histogram
# istio_tcp_connections_opened_total — TCP connections
```

---

## 🔍 Istio vs Linkerd vs Cilium Service Mesh

| | Istio | Linkerd | Cilium Service Mesh |
|---|---|---|---|
| **Proxy** | Envoy (heavy) | Linkerd2-proxy (Rust, light) | eBPF (no sidecar) |
| **Memory/pod** | ~50MB extra | ~10MB extra | ~0MB extra |
| **Complexity** | High | Medium | Medium |
| **L7 features** | Full (header routing, JWT, WASM) | Good (HTTP, gRPC) | Growing |
| **Non-HTTP** | ✅ Full TCP | ✅ | ✅ |
| **WASM extensions** | ✅ | ❌ | ❌ |
| **Best for** | Advanced features, large orgs | Simplicity, lower overhead | eBPF shops, avoid sidecars |

**Choose Istio if:** You need advanced traffic management, WASM extensions, or your org has Istio expertise.

**Choose Linkerd if:** You want a service mesh with less operational overhead.

**Choose Cilium:** If you're already using Cilium as your CNI and want to avoid sidecars entirely.
