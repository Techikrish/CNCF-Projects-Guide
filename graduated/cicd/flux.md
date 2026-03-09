# 🔄 Flux

> **Maturity:** 🟢 Graduated | **Category:** GitOps Continuous Delivery
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Weaveworks (2016)

---

## 🧠 What Is Flux?

Like Argo CD, Flux implements GitOps — your Git repository is the source of truth for your Kubernetes cluster, and Flux continuously reconciles the cluster state to match what's in Git.

Flux's design philosophy is **Kubernetes-native and API-first**. There's no web UI — everything is CRDs and CLI. Flux is built as a set of composable controllers, each responsible for one concern (source management, Helm releases, Kustomize, image automation). This makes it simpler to understand and extend.

---

## 🏗️ Flux Components

| Component | What It Does |
|---|---|
| **source-controller** | Watches Git repos, Helm repos, OCI artifacts for changes |
| **kustomize-controller** | Applies Kustomize and plain YAML manifests from sources |
| **helm-controller** | Manages HelmRelease resources (Helm deploys managed by CRD) |
| **notification-controller** | Sends alerts (Slack, etc.) and receives webhooks |
| **image-reflector-controller** | Scans image registries for new tags |
| **image-automation-controller** | Auto-updates image tags in Git (closes the loop) |

---

## 🔧 Installation (Bootstrap)

```bash
# Install flux CLI
curl -s https://fluxcd.io/install.sh | sudo bash

# Check prerequisites
flux check --pre

# Bootstrap Flux on your cluster (connects to GitHub)
# This installs Flux AND creates a repo with Flux config
flux bootstrap github \
  --owner=company-org \
  --repository=k8s-fleet \
  --branch=main \
  --path=clusters/production \      # Flux will manage this path
  --personal=false \                # org repo
  --token-auth                      # use GITHUB_TOKEN env variable

# After bootstrap, Flux is installed and watching:
# github.com/company-org/k8s-fleet/clusters/production/
```

---

## 🔧 Core Objects

### GitRepository — Define Your Source

```yaml
# GitRepository: watch a Git repo, check every 1 minute for changes
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: k8s-manifests
  namespace: flux-system
spec:
  interval: 1m0s
  url: https://github.com/company/k8s-manifests
  ref:
    branch: main
  secretRef:
    name: github-creds    # K8s Secret with GitHub token
```

### Kustomization — Apply Manifests

```yaml
# Apply everything in the apps/production directory
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps-production
  namespace: flux-system
spec:
  interval: 10m0s           # re-reconcile every 10 minutes
  path: ./apps/production   # path inside the GitRepository
  prune: true               # delete resources removed from Git
  sourceRef:
    kind: GitRepository
    name: k8s-manifests
  targetNamespace: production
  healthChecks:             # wait for these to be healthy before reporting success
  - apiVersion: apps/v1
    kind: Deployment
    name: payment-service
    namespace: production
  postBuild:
    substituteFrom:
    - kind: ConfigMap
      name: cluster-vars   # substitute ${CLUSTER_NAME} variables in manifests
```

### HelmRelease — Helm Deployments as CRDs

```yaml
# HelmRelease: Flux manages your Helm deployment declaratively
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: prometheus
  namespace: monitoring
spec:
  interval: 1h
  chart:
    spec:
      chart: kube-prometheus-stack
      version: ">=55.0.0 <56.0.0"    # semver range
      sourceRef:
        kind: HelmRepository
        name: prometheus-community
        namespace: flux-system
  values:
    prometheus:
      prometheusSpec:
        retention: 30d
        storageSpec:
          volumeClaimTemplate:
            spec:
              storageClassName: fast-ssd
              resources:
                requests:
                  storage: 100Gi
    grafana:
      adminPassword: "${GRAFANA_PASSWORD}"    # substituted from secret
  valuesFrom:
  - kind: Secret
    name: prometheus-additional-values    # merge values from a K8s Secret
    optional: true
  install:
    remediation:
      retries: 3     # retry 3 times if install fails
  upgrade:
    remediation:
      retries: 3
      remediateLastFailure: true   # rollback if last upgrade failed
    cleanupOnFail: true
```

---

## 🔧 Image Automation — Auto-Update Image Tags

Flux's image automation feature automatically updates image tags in Git when new images are pushed to a registry:

```yaml
# Step 1: Scan registry for new image tags
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageRepository
metadata:
  name: payment-service
  namespace: flux-system
spec:
  image: registry.company.com/payment-service
  interval: 5m
  secretRef:
    name: registry-credentials

---
# Step 2: Define which tags to track
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImagePolicy
metadata:
  name: payment-service
  namespace: flux-system
spec:
  imageRepositoryRef:
    name: payment-service
  policy:
    semver:
      range: ">=2.0.0 <3.0.0"    # only track v2.x.x tags

---
# Step 3: Auto-commit image updates back to Git
apiVersion: image.toolkit.fluxcd.io/v1beta1
kind: ImageUpdateAutomation
metadata:
  name: flux-system
  namespace: flux-system
spec:
  interval: 30m
  sourceRef:
    kind: GitRepository
    name: k8s-manifests
  git:
    checkout:
      ref:
        branch: main
    commit:
      author:
        email: fluxbot@company.com
        name: FluxBot
      messageTemplate: |
        Auto-update images in production

        Updated:
        {{ range .Updated.Images -}}
        - {{ . }}
        {{ end -}}
    push:
      branch: main
  update:
    path: ./apps/production
    strategy: Setters
```

In your manifest, add a marker comment:
```yaml
# In your deployment.yaml
- image: registry.company.com/payment-service:v2.1.0 # {"$imagepolicy": "flux-system:payment-service"}
```

Flux updates this line automatically when a new v2.x.x image appears.

---

## 🔧 Flux CLI — Day-to-Day Commands

```bash
# Check everything is healthy
flux check
flux get all -n flux-system

# See reconciliation status
flux get kustomizations
flux get helmreleases -A
flux get sources git -A

# Force reconciliation (re-sync from Git now)
flux reconcile source git k8s-manifests
flux reconcile kustomization apps-production
flux reconcile helmrelease prometheus -n monitoring

# Watch reconciliation
flux get kustomizations --watch

# Trace an issue
flux logs --follow --level=error

# Suspend reconciliation (stop syncing, useful for emergency manual changes)
flux suspend kustomization apps-production
flux resume kustomization apps-production

# Check image policies
flux get images all
```

---

## 🔔 Notifications

```yaml
# Send alerts to Slack when deployments fail or succeed
apiVersion: notification.toolkit.fluxcd.io/v1beta3
kind: Provider
metadata:
  name: slack-production
  namespace: flux-system
spec:
  type: slack
  channel: production-deployments
  secretRef:
    name: slack-webhook-url

---
apiVersion: notification.toolkit.fluxcd.io/v1beta3
kind: Alert
metadata:
  name: alert-production
  namespace: flux-system
spec:
  providerRef:
    name: slack-production
  eventSeverity: info
  eventSources:
  - kind: Kustomization
    name: "*"           # all kustomizations
  - kind: HelmRelease
    name: "*"
  exclusionList:
  - "no changes"        # don't alert when nothing changed
```
