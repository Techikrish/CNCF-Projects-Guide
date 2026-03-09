# 🔑 Keycloak

> **Maturity:** 🟡 Incubating | **Category:** Identity & Access Management
> **Language:** Java/Quarkus | **License:** Apache 2.0 | **Created by:** Red Hat

---

## 🧠 What Is Keycloak?

Keycloak is an open-source **Identity Provider (IdP)** and **IAM (Identity and Access Management)** server. It provides: single sign-on (SSO), social login (Google/GitHub/etc.), LDAP/AD integration, OAuth2, OpenID Connect, SAML, MFA, and a user management portal.

In a Kubernetes environment, Keycloak lets your microservices **delegate authentication to a centralized server** instead of each service managing its own users, passwords, and tokens.

---

## 🏗️ Where Keycloak Fits

```
User visits app.company.com
     │ not authenticated
     ▼
App redirects to Keycloak (sso.company.com)
     │ user logs in (LDAP/SSO/MFA)
     ▼
Keycloak issues JWT (access_token + refresh_token)
     │ redirect back to app with token
     ▼
App validates JWT signature with Keycloak public key
     │ token contains: user ID, email, roles, groups
     ▼
App allows/denies access based on roles in token
     │
     ▼ Service-to-service:
Service A calls Service B with Bearer token
     │ Service B validates JWT signature
     ▼ (no Keycloak call needed — stateless validation)
```

---

## 🔧 Installation

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install keycloak bitnami/keycloak \
  --namespace keycloak \
  --create-namespace \
  --set auth.adminUser=admin \
  --set auth.adminPassword=changeme-use-secret \
  --set postgresql.auth.password=changeme-db \
  --set ingress.enabled=true \
  --set ingress.hostname=sso.company.com
```

---

## 🔧 Protecting APIs with Keycloak

### Configure Your API to Validate JWTs

```python
# FastAPI example — validate JWT from Keycloak
from fastapi import Depends, HTTPException
from fastapi.security import HTTPBearer
import httpx
from jose import jwt, JWTError

KEYCLOAK_URL = "https://sso.company.com"
REALM = "production"
AUDIENCE = "payment-service"

# Fetch Keycloak's public key (for offline JWT validation)
async def get_public_key():
    async with httpx.AsyncClient() as client:
        r = await client.get(f"{KEYCLOAK_URL}/realms/{REALM}/protocol/openid-connect/certs")
        return r.json()

security = HTTPBearer()

async def get_current_user(token = Depends(security)):
    try:
        payload = jwt.decode(
            token.credentials,
            algorithms=["RS256"],
            audience=AUDIENCE,
            options={"verify_aud": True}
        )
        # payload contains: sub (user ID), email, realm_access.roles, groups
        return payload
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

@app.post("/payments")
async def create_payment(user = Depends(get_current_user)):
    if "payment-write" not in user.get("realm_access", {}).get("roles", []):
        raise HTTPException(status_code=403, detail="Missing payment-write role")
    # Process payment
```

### Kubernetes + Keycloak via OAuth2 Proxy

```yaml
# Protect any Kubernetes service with Keycloak auth — no code changes
# Deploy oauth2-proxy as a sidecar or per-namespace

apiVersion: apps/v1
kind: Deployment
metadata:
  name: oauth2-proxy
  namespace: production
spec:
  template:
    spec:
      containers:
      - name: oauth2-proxy
        image: quay.io/oauth2-proxy/oauth2-proxy:latest
        args:
        - --provider=keycloak-oidc
        - --oidc-issuer-url=https://sso.company.com/realms/production
        - --client-id=payment-service
        - --email-domain=company.com
        - --upstream=http://localhost:8080
        - --http-address=0.0.0.0:4180
        env:
        - name: OAUTH2_PROXY_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: keycloak-client-secret
              key: secret
        - name: OAUTH2_PROXY_COOKIE_SECRET
          valueFrom:
            secretKeyRef:
              name: keycloak-client-secret
              key: cookie_secret
```
