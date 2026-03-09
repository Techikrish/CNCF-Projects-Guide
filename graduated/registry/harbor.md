# 🏖️ Harbor

> **Maturity:** 🟢 Graduated | **Category:** Container Registry
> **Language:** Go | **License:** Apache 2.0 | **Created by:** VMware (2016)

---

## 🧠 What Is Harbor and Why Run Your Own Registry?

Docker Hub, ECR, GCR, GHCR — why run your own registry? Because:

1. **Security scanning:** Harbor scans every pushed image for CVEs automatically. You can block deployment of Critical/High vulnerability images at the registry level.
2. **Image signing:** Enforces that only Cosign/Notary-signed images can be pulled.
3. **Proxy caching:** Cache Docker Hub and other registries — protects against rate limits.
4. **RBAC:** Team A can push, Team B can only pull. Per-project permissions.
5. **Replication:** Sync images to/from ECR, GCR, other Harbor instances.
6. **Data sovereignty:** Images stay in your infrastructure.

---

## 🔧 Installation

```bash
helm repo add harbor https://helm.goharbor.io
helm install harbor harbor/harbor \
  --namespace harbor \
  --create-namespace \
  --set expose.type=ingress \
  --set expose.ingress.hosts.core=registry.company.com \
  --set externalURL=https://registry.company.com \
  --set persistence.persistentVolumeClaim.registry.size=500Gi \
  --set harborAdminPassword=changeme-use-secret
```

---

## 🔧 Kubernetes Integration

```bash
# Create pull secret for your namespace
kubectl create secret docker-registry harbor-creds \
  --docker-server=registry.company.com \
  --docker-username=robot-account \
  --docker-password=<robot-token> \
  --namespace production

# Attach to default service account — all pods use it automatically
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "harbor-creds"}]}' \
  -n production
```

---

## 🔧 Scanning and Security Policy

In Harbor UI → Project → Configuration:
- Enable "Automatically scan images on push"
- Enable "Prevent vulnerable images" with severity threshold "High"

Now any image with Critical/High CVEs cannot be pulled by Kubernetes.

```bash
# Scan image via CLI / API
curl -X POST \
  "https://registry.company.com/api/v2.0/projects/payment-team/repositories/payment-service/artifacts/v2.1.0/scan" \
  -H "Authorization: Basic $(echo -n 'admin:password' | base64)"

# Check scan results
curl "https://registry.company.com/api/v2.0/projects/payment-team/repositories/payment-service/artifacts/v2.1.0/additions/vulnerabilities" \
  -H "Authorization: Basic $(echo -n 'admin:password' | base64)" | jq '.["application/vnd.security.vulnerability.report; version=1.1"].vulnerabilities[] | select(.severity == "Critical")'
```

---

## 🔧 Proxy Cache (Docker Hub Mirror)

```
Harbor → Proxy Cache Project → Docker Hub
              ↑
   K8s nodes pull from Harbor
   Harbor caches the image
   No Docker Hub rate limits in CI/CD
```

Create in UI: New Project → Enable Proxy Cache → Select Docker Hub endpoint.

Then pull via: `registry.company.com/dockerhub-proxy/library/nginx:latest`
