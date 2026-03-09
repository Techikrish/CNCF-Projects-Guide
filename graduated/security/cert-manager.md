# 🔐 cert-manager

> **Maturity:** 🟢 Graduated | **Category:** TLS Certificate Automation
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Jetstack (now Venafi)

---

## 🧠 What Is cert-manager and Why Does It Exist?

TLS certificates expire. Without cert-manager, a human must notice a certificate is about to expire, generate a CSR, get it signed by a CA, update the Kubernetes Secret, and restart the affected pods — ideally before the cert expires. Miss the rotation and you get a production outage with certificate errors.

**cert-manager automates the entire lifecycle:** It issues certificates from Let's Encrypt, HashiCorp Vault, Venafi, or your own internal CA — and automatically renews them 30 days before expiry. Your team never thinks about certificate expiry again.

---

## 🏗️ How It Works

```
cert-manager Controller (watches for Certificate resources)
     │
     ▼
Certificate CRD created in Kubernetes
     │ cert-manager processes it
     ▼
Challenge (prove you own the domain)
  ├── HTTP01: serve a file at http://yourdomain.com/.well-known/acme-challenge/
  │           cert-manager auto-configures your Ingress to serve it
  └── DNS01:  create a TXT record in your DNS zone
              cert-manager uses your DNS provider's API to do this automatically
     │
     ▼
Certificate Signed by CA (Let's Encrypt, Vault, etc.)
     │
     ▼
Kubernetes Secret created (tls.crt + tls.key)
     │
     ▼
Your Ingress/pod uses the Secret for TLS
     │
     ▼
cert-manager monitors: 30 days before expiry → renews automatically
```

---

## 🔧 Installation

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true    # install CRDs automatically
```

---

## 🔧 Setting Up Let's Encrypt (Free Public Certificates)

```yaml
# ClusterIssuer — a certificate authority config, cluster-wide
# Use "letsencrypt-staging" first to test (won't create real certs, no rate limits)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: ops@company.com
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
    - http01:
        ingress:
          class: nginx   # your ingress class

---
# Production issuer (real certs — has rate limits: 50 certs/week per domain)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@company.com
    privateKeySecretRef:
      name: letsencrypt-production-account-key
    solvers:
    - http01:
        ingress:
          class: nginx
    # DNS01 solver for wildcard certs
    - dns01:
        route53:
          region: us-east-1
          hostedZoneID: ZXXXXXXXXXXXXX
      selector:
        dnsNames:
        - "*.company.com"   # wildcard cert via DNS01
```

---

## 🔧 Requesting a Certificate

```yaml
# Certificate CRD — explicitly request a cert
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-company-com
  namespace: production
spec:
  secretName: api-company-com-tls   # where cert-manager stores the signed cert
  duration: 2160h                    # 90 days (Let's Encrypt default)
  renewBefore: 720h                  # renew 30 days before expiry
  isCA: false
  privateKey:
    algorithm: RSA
    encoding: PKCS1
    size: 2048
  usages:
  - server auth
  - client auth
  dnsNames:
  - api.company.com
  - www.api.company.com
  issuerRef:
    name: letsencrypt-production
    kind: ClusterIssuer
```

Or let your Ingress request it automatically (easiest approach):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payment-api
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-production"  # just add this annotation
spec:
  tls:
  - hosts:
    - api.company.com
    secretName: api-company-com-tls    # cert-manager creates this Secret automatically
  rules:
  - host: api.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: payment-service
            port:
              number: 80
```

---

## 🔧 HashiCorp Vault as Internal CA

For internal services that don't need public certificates:
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: vault-issuer
spec:
  vault:
    server: https://vault.company.com
    path: pki/sign/company-dot-com   # Vault PKI path
    auth:
      kubernetes:
        mountPath: /v1/auth/kubernetes
        role: cert-manager
        secretRef:
          name: cert-manager-vault-token
          key: token
```

---

## 📊 Monitoring Certificate Expiry

```bash
# Check all certificates in the cluster
kubectl get certificates -A

# Check certificate status
kubectl describe certificate api-company-com -n production

# Check if the challenge is failing
kubectl describe challenge -n production

# Prometheus alert for expiring certs
# cert-manager exports this metric:
# certmanager_certificate_expiration_timestamp_seconds

# Alert 14 days before expiry
- alert: CertificateExpiringSoon
  expr: |
    (certmanager_certificate_expiration_timestamp_seconds - time()) / 86400 < 14
  labels:
    severity: warning
  annotations:
    summary: "Certificate {{ $labels.name }} in {{ $labels.namespace }} expires in {{ $value | humanizeDuration }}"
```

---

## 💡 Common Gotchas

**HTTP01 challenge failing:** The ingress controller needs to be running and route traffic before cert-manager can complete the challenge. Check that your ingress is working first.

**Rate limits:** Let's Encrypt limits 50 certificates per domain per week. Use staging issuer to test. Don't request certificates in CI/CD loops.

**Wildcard certs require DNS01:** `*.company.com` only works with DNS01 challenge, not HTTP01. You need your DNS provider API access.
