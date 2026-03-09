# 🕸️ Service Mesh Comparison: Cilium vs Istio vs Linkerd

---

## What Problem Are We Solving?

All three provide: mutual TLS (mTLS), load balancing, observability metrics, and some form of traffic management. They differ in how much operational complexity they introduce, what proxy they use, and what features they support.

---

## Quick Decision Tree

```
Do you need a service mesh at all?
  ├── < 10 services? → NO — use NetworkPolicy + cert-manager
  ├── Need mTLS only? → Linkerd (simplest)
  ├── Need mTLS + canary/A/B/circuit breaking? → Istio
  └── Already using Cilium as CNI? → Cilium Service Mesh (no sidecars)
```

---

## Feature Comparison

| Feature | Cilium | Istio | Linkerd |
|---|---|---|---|
| **Proxy** | eBPF (kernel) | Envoy (sidecar) | linkerd2-proxy Rust (sidecar) |
| **Memory overhead/pod** | ~0 MB | ~50 MB | ~10 MB |
| **CPU overhead** | Minimal | Moderate | Low |
| **mTLS** | ✅ | ✅ | ✅ |
| **L7 traffic routing** | Limited | ✅ Full | ✅ Basic |
| **Canary / weight-based** | Limited | ✅ | ✅ |
| **Circuit breaking** | ✅ | ✅ | ✅ |
| **Retries/timeouts** | ✅ | ✅ | ✅ |
| **JWT validation** | ❌ | ✅ | ❌ |
| **WASM extensions** | ❌ | ✅ | ❌ |
| **Multi-cluster** | ✅ Cluster Mesh | ✅ | ✅ |
| **Install complexity** | Medium | High | Low |
| **Troubleshooting** | Medium | Hard | Easy |
| **K8s RBAC integration** | ✅ | ✅ | Limited |
| **Non-HTTP TCP** | ✅ | ✅ | ✅ |
| **Observability UI** | Hubble | Kiali | Built-in dashboard |

---

## Resource Usage at Scale (500 pods)

| | Cilium | Istio | Linkerd |
|---|---|---|---|
| **Extra memory** | ~200 MB total (eBPF maps) | ~25 GB (50 MB × 500 sidecars) | ~5 GB (10 MB × 500 sidecars) |
| **Extra CPU** | Minimal | ~0.5 vCPU per sidecar | ~0.1 vCPU per sidecar |
| **Extra containers** | 0 | 1 per pod (Envoy) | 1 per pod (linkerd-proxy) |

**At 500 pods: Istio adds ~25GB memory to your cluster. Linkerd adds ~5GB. Cilium adds ~200MB.**

---

## When to Choose Each

### Choose Cilium Service Mesh When:
- You're already running Cilium as your CNI (common on EKS, self-managed)
- You want to avoid the sidecar injection overhead entirely
- You need L4 encryption + basic observability and the eBPF approach fits your team
- Your cluster is large (1000+ pods) and sidecar overhead matters

### Choose Linkerd When:
- You want mTLS + observability with minimal operational overhead
- Your team doesn't have Istio/Envoy expertise
- You want a service mesh that "just works" without deep configuration
- You're running on resource-constrained infrastructure

### Choose Istio When:
- You need advanced L7 traffic management (weighted routing, header-based routing, fault injection)
- You need JWT/OIDC validation at the proxy layer
- You need WASM extensions for custom logic in the data plane
- You have dedicated platform engineering resources to manage it
- Your org already has Istio expertise

---

## Installation Complexity Comparison

**Linkerd (simplest):**
```bash
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -
kubectl annotate namespace production linkerd.io/inject=enabled
# Done. mTLS working.
```

**Cilium (moderate):**
```bash
helm install cilium cilium/cilium --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set hubble.enabled=true
# Done. mTLS via WireGuard:
# --set encryption.enabled=true --set encryption.type=wireguard
```

**Istio (complex):**
```bash
istioctl install --set profile=default
kubectl label namespace production istio-injection=enabled
# Then create: PeerAuthentication (strict mTLS), AuthorizationPolicies,
# VirtualServices, DestinationRules, Gateways...
# Ongoing: manage Envoy version upgrades, sidecar restart cycles, CRD updates
```
