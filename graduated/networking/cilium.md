# 🐝 Cilium

> **Maturity:** 🟢 Graduated | **Category:** CNI Networking, Security, Observability
> **Language:** Go + eBPF (C) | **License:** Apache 2.0 | **Created by:** Isovalent (2015)

---

## 🧠 What Is Cilium and Why Is It Different?

Every Kubernetes cluster needs a **CNI (Container Network Interface)** — the component that gives pods IP addresses and makes them able to talk to each other. Traditional CNIs (Flannel, Calico) use iptables to implement this.

Cilium replaced iptables with **eBPF** — a technology that lets you run sandboxed programs directly in the Linux kernel without modifying kernel source code. This is a fundamental architectural shift:

**The iptables problem:** iptables rules are a linked list. Kubernetes clusters can have 100,000+ iptables rules. Every packet traverses the entire chain. Performance degrades linearly with the number of rules. Updating a rule requires rebuilding the entire list — at 100k rules, each Service update takes seconds.

**The eBPF solution:** eBPF programs are compiled to efficient bytecode and loaded into the kernel. They use hash maps for lookups — O(1) regardless of cluster size. A cluster with 10 services and 10,000 services both have the same packet processing latency.

Additionally, eBPF gives Cilium visibility into **every packet at the kernel level** — enabling deep observability and L7 security policies without proxies.

---

## 🏗️ What Cilium Provides

Cilium is not just a CNI — it's a complete networking, security, and observability platform:

```
Your Application Pod
       │
   eBPF programs (loaded into kernel — hook on packet send/receive)
       │
   ┌───▼──────────────────────────────────────────────────────┐
   │                     CILIUM FEATURES                       │
   │                                                           │
   │  L3/L4 Network Policy  ─── "pod A can talk to pod B"     │
   │  L7 Policy (HTTP/gRPC) ─── "allow GET /api but not POST" │
   │  Load Balancing (kube-proxy replacement)                  │
   │  Encryption (WireGuard / IPsec between nodes)            │
   │  Service Mesh (no sidecars — eBPF handles mTLS)          │
   │  Bandwidth Manager (rate limiting)                        │
   │  Multi-cluster (Cluster Mesh)                             │
   │                                                           │
   │  Hubble ──── Flow visibility / network observability      │
   └───────────────────────────────────────────────────────────┘
       │
   Linux Kernel (namespace + routing)
```

---

## 🔧 Installing Cilium

```bash
# Add Cilium Helm repository
helm repo add cilium https://helm.cilium.io/
helm repo update

# Standard installation (replacing kube-proxy)
helm install cilium cilium/cilium \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=<API_SERVER_IP> \    # your control plane IP
  --set k8sServicePort=6443 \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

# Verify installation
cilium status --wait
cilium connectivity test  # runs 50+ connectivity tests (takes ~5 minutes)
```

---

## 🔧 Network Policies — Allow Only What You Need

Without network policies, every pod in Kubernetes can talk to every other pod. That's a flat network — fine for dev, terrible for security in production. One compromised pod can reach your database, your payment service, everything.

Cilium supports the standard Kubernetes NetworkPolicy spec, plus its own `CiliumNetworkPolicy` for L7 policies.

### Default Deny (Start Locked Down)
```yaml
# Block ALL ingress/egress in the production namespace by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}    # applies to ALL pods in namespace
  policyTypes:
  - Ingress
  - Egress
```

### Allow Specific Communication
```yaml
# Allow payment-service to receive traffic from api-gateway and fraud-service only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-payment-service-ingress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: api-gateway
    - podSelector:
        matchLabels:
          app: fraud-service
    ports:
    - protocol: TCP
      port: 8080
```

```yaml
# Allow payment-service to call database and external payment gateway only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-payment-service-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
  - Egress
  egress:
  # Allow DNS (always needed)
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
  # Allow database access
  - to:
    - podSelector:
        matchLabels:
          app: postgres
      namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: databases
    ports:
    - protocol: TCP
      port: 5432
  # Allow external payment API
  - to:
    - ipBlock:
        cidr: 52.89.214.0/24   # Stripe's IP range
    ports:
    - protocol: TCP
      port: 443
```

### L7 Policy (HTTP) — Cilium-Only Feature
```yaml
# This is something iptables-based CNIs cannot do — only Cilium can
# Block all calls EXCEPT GET /api/v1/* — prevents accidental data modification
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: payment-api-l7-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: payment-service
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: api-gateway
    toPorts:
    - ports:
      - port: "8080"
        protocol: TCP
      rules:
        http:
        - method: "GET"
          path: "/api/v1/.*"
        - method: "POST"
          path: "/api/v1/payments"   # only allow POST to this specific path
```

---

## 🔭 Hubble — Network Observability

Hubble is Cilium's built-in observability layer. It records every network flow through your cluster in real-time — which pod talked to which pod, which connections were dropped by policy, and HTTP request details.

```bash
# Enable Hubble (if not enabled at install)
cilium hubble enable --ui

# Install Hubble CLI
export HUBBLE_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/hubble/master/stable.txt)
curl -L --remote-name-all https://github.com/cilium/hubble/releases/download/$HUBBLE_VERSION/hubble-linux-amd64.tar.gz
tar xzvf hubble-linux-amd64.tar.gz
sudo install hubble /usr/local/bin

# Port-forward Hubble Relay
kubectl port-forward -n kube-system svc/hubble-relay 4245:80 &
hubble status

# Watch all flows in production namespace
hubble observe --namespace production

# Watch flows for a specific pod
hubble observe --pod payment-service-7d4b9-xk2p --namespace production

# Watch DROPPED flows (policy violations)
hubble observe --namespace production --verdict DROPPED

# Watch HTTP flows
hubble observe --namespace production --protocol http

# Open Hubble UI
kubectl port-forward -n kube-system svc/hubble-ui 12000:80
# Visit localhost:12000 for service map visualization
```

---

## ⚡ Cilium Service Mesh (No Sidecars)

Traditional service meshes (Istio, Linkerd) inject a sidecar proxy into every pod. This means every pod runs two containers — the app container AND the proxy container — consuming ~50MB additional memory per pod.

Cilium's service mesh **moves the proxy logic into eBPF in the kernel**, eliminating sidecars entirely. Same features (mTLS, L7 policy, load balancing), zero sidecar overhead.

```bash
# Enable Cilium Service Mesh (mutual TLS without sidecars)
helm upgrade cilium cilium/cilium \
  --namespace kube-system \
  --reuse-values \
  --set encryption.enabled=true \
  --set encryption.type=wireguard
  # All pod-to-pod traffic is now encrypted with WireGuard — no sidecars needed
```

---

## 🌐 Cluster Mesh — Multi-Cluster Networking

Connect 2+ Kubernetes clusters so pods in different clusters can communicate as if they were in the same cluster — by IP, by Service name, with mutual TLS.

```bash
# Connect two clusters
cilium clustermesh enable --cluster-name cluster-a --cluster-id 1
cilium clustermesh enable --cluster-name cluster-b --cluster-id 2

cilium clustermesh connect --destination-context cluster-b --source-context cluster-a
cilium clustermesh status

# Now pods in cluster-a can reach Services in cluster-b by DNS name
# payment-service.production.svc.cluster.local resolves across clusters
```

---

## 🔍 Cilium vs Calico vs Flannel

| | Cilium | Calico | Flannel |
|---|---|---|---|
| **Data plane** | eBPF | iptables/eBPF | VXLAN |
| **L7 network policy** | ✅ HTTP/gRPC | ❌ | ❌ |
| **kube-proxy replacement** | ✅ | ✅ | ❌ |
| **Observability (Hubble)** | ✅ Rich | ❌ | ❌ |
| **Service mesh** | ✅ No sidecars | ❌ | ❌ |
| **BGP routing** | ✅ | ✅ Best | ❌ |
| **Encryption** | WireGuard/IPsec | WireGuard | ❌ |
| **Multi-cluster** | ✅ Cluster Mesh | Limited | ❌ |
| **Performance at scale** | 🏆 Best | Good | Poor |
| **Learning curve** | High | Medium | Low |
| **Best for** | Production, security-first | BGP networking | Learning/dev |

## 📊 SRE Debugging with Cilium

```bash
# Check Cilium agent status on all nodes
kubectl get pods -n kube-system -l k8s-app=cilium

# Check a specific node's Cilium agent
kubectl exec -n kube-system cilium-xxxxx -- cilium status

# Why is traffic being dropped?
kubectl exec -n kube-system cilium-xxxxx -- cilium monitor --type drop

# Check which policies are applied to a pod
kubectl exec -n kube-system cilium-xxxxx -- cilium endpoint list
kubectl exec -n kube-system cilium-xxxxx -- \
  cilium endpoint get <endpoint-id>

# Connectivity test (runs 50+ scenarios)
cilium connectivity test

# See BPF maps (advanced)
kubectl exec -n kube-system cilium-xxxxx -- cilium bpf lb list
```
