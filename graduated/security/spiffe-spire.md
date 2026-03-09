# 🪪 SPIFFE & SPIRE

> **Maturity:** 🟢 Graduated | **Category:** Workload Identity
> **Language:** Go | **License:** Apache 2.0

---

## 🧠 What Are SPIFFE and SPIRE?

**The problem:** How do services prove their identity to each other? In a Kubernetes cluster, any pod can claim to be any service. Service meshes like Istio solve this with mTLS — but they use their own identity system. What about services outside Kubernetes? What about a Lambda calling your K8s service?

**SPIFFE** (Secure Production Identity Framework For Everyone) is a **standard** for workload identity. It defines a universal identity format called an **SVID (SPIFFE Verifiable Identity Document)** and the protocol for issuing/rotating them.

**SPIRE** (SPIFFE Runtime Environment) is the **implementation** of SPIFFE — the software that runs in your cluster to issue SVIDs.

**The SPIFFE ID format:** `spiffe://trust-domain/path` — for example:
- `spiffe://company.com/k8s/production/ns/payment-service/sa/payment-service`
- `spiffe://company.com/aws/us-east-1/lambda/invoice-processor`

Every workload gets a cryptographically verifiable identity, regardless of where it runs. A Kubernetes pod and an AWS Lambda can authenticate to each other using SPIFFE IDs.

---

## 🏗️ How SPIRE Works

```
SPIRE Server (runs in cluster)
  └── Manages certificate authority
  └── Issues SVIDs (X.509 certificates or JWTs)
  └── Stores workload entries (which pod gets which identity)

SPIRE Agent (DaemonSet — runs on every node)
  └── Attests the node to the server (verifies the node is trustworthy)
  └── Attests workloads (verifies which pod is asking for an SVID)
  └── Provides SVIDs to workloads via Unix socket

Your Workload
  └── Calls SPIRE Agent via Workload API
  └── Gets X.509 SVID (cert + key) — valid for 1 hour
  └── Auto-rotated before expiry
  └── Uses the cert for mTLS with other services
```

---

## 🔧 Installation

```bash
helm repo add spiffe https://spiffe.github.io/helm-charts-hardened/
helm install spire spiffe/spire \
  --namespace spire-system \
  --create-namespace
```

---

## 🔧 Configuring Workload Entries

```yaml
# Register which Kubernetes service account gets which SPIFFE ID
apiVersion: spire.spiffe.io/v1alpha1
kind: ClusterSPIFFEID
metadata:
  name: payment-service-identity
spec:
  spiffeIDTemplate: "spiffe://company.com/k8s/{{ .PodMeta.Namespace }}/{{ .PodMeta.Name }}"
  podSelector:
    matchLabels:
      app: payment-service
  namespaceSelector:
    matchExpressions:
    - key: kubernetes.io/metadata.name
      operator: In
      values: [production]
```

---

## 🔧 Using SVIDs in Applications

```go
import "github.com/spiffe/go-spiffe/v2/workloadapi"

// Fetch SVID from SPIRE Agent (via Unix socket)
ctx := context.Background()
client, err := workloadapi.New(ctx)
defer client.Close()

// Get X.509 SVID — updates automatically before expiry
svid, err := client.FetchX509SVID(ctx)
// svid.ID.String() = "spiffe://company.com/k8s/production/payment-service-7d4b9"
// svid.Certificates = []*x509.Certificate
// svid.PrivateKey = crypto.PrivateKey

// Build TLS config using the SVID for mTLS
tlsConfig, err := tlsconfig.MTLSClientConfig(svid, x509Source, tlsconfig.AuthorizeSPIFFEID(
    spiffeid.RequireIDFromString("spiffe://company.com/k8s/production/ns/database"),
))
// Now make mTLS requests — both sides verify each other's SPIFFE ID
```

---

## 💡 Why SPIFFE/SPIRE vs Istio mTLS

| | SPIFFE/SPIRE | Istio mTLS |
|---|---|---|
| **Scope** | Any workload (K8s, VMs, Lambda, ECS) | Kubernetes only |
| **Standard** | Open standard — vendor neutral | Istio-specific |
| **No proxy required** | ✅ App uses SDK directly | ❌ Requires Envoy sidecar |
| **Multi-platform** | ✅ | ❌ |
| **Complexity** | Higher | Lower for K8s-only |
| **Best for** | Multi-cloud, hybrid, multi-platform identity | K8s-only service mesh |
