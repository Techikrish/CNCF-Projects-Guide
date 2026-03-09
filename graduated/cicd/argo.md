# 🐙 Argo (Argo CD, Argo Workflows, Argo Rollouts, Argo Events)

> **Maturity:** 🟢 Graduated | **Category:** GitOps & CI/CD
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Intuit (2017)

---

## 🧠 What Is Argo and Why Does It Exist?

Argo is not one tool — it's a **family of four tools** that together cover the complete CI/CD and workflow lifecycle on Kubernetes:

| Tool | Problem It Solves |
|---|---|
| **Argo CD** | "How do I continuously sync my Git repository to my Kubernetes cluster?" (GitOps) |
| **Argo Workflows** | "How do I run multi-step DAG pipelines on Kubernetes?" (CI, ML pipelines, data pipelines) |
| **Argo Rollouts** | "How do I deploy new versions safely with canary/blue-green?" (Progressive delivery) |
| **Argo Events** | "How do I trigger workflows when things happen?" (Event-driven automation) |

You can use any of them independently. Most teams start with Argo CD, then add Argo Rollouts for safe deployments.

---

## Part 1: Argo CD — GitOps Continuous Delivery

### What Is GitOps?

The idea: Git is the **single source of truth** for everything in your cluster. You never `kubectl apply` in production directly. Instead:

1. Developer pushes a change to Git
2. Argo CD detects the change
3. Argo CD applies it to Kubernetes
4. If cluster drifts from Git (someone runs kubectl manually), Argo CD detects and can auto-correct

**Benefits:** Full audit trail (git log is your deployment history), easy rollback (git revert), code review for infrastructure changes, disaster recovery (rebuild cluster from Git).

### How Argo CD Works

```
Git Repository (source of truth)
  └── k8s/
       ├── production/
       │   ├── deployment.yaml
       │   ├── service.yaml
       │   └── kustomization.yaml
       └── staging/
           └── ...

Argo CD Controller (runs in cluster)
  ├── Watches Git repo (polls every 3 min or webhook)
  ├── Compares Git state vs Kubernetes state
  ├── If different → shows as "OutOfSync"
  └── Auto-sync ON → applies the diff automatically

Kubernetes API Server
  └── Cluster state (what's actually running)
```

### Installing Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Get initial admin password (admin username is always "admin")
argocd admin initial-password -n argocd
# OR
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Port-forward UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Login via CLI
argocd login localhost:8080 --username admin --password <password> --insecure
```

### Connecting Your Repository and Creating an Application

```bash
# Add repository (HTTPS)
argocd repo add https://github.com/company/k8s-manifests \
  --username git \
  --password <github-token>

# Add repository (SSH)
argocd repo add git@github.com:company/k8s-manifests \
  --ssh-private-key-path ~/.ssh/id_rsa
```

```yaml
# Application CRD — the core object in Argo CD
# This tells Argo CD: "Watch this Git path, sync to this cluster namespace"
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service-production
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io   # deletes K8s resources when Application is deleted
spec:
  project: default
  source:
    repoURL: https://github.com/company/k8s-manifests
    targetRevision: main            # branch, tag, or commit SHA
    path: apps/payment-service/production
    # For Helm charts:
    # helm:
    #   releaseName: payment-service
    #   valueFiles:
    #   - values-production.yaml
    # For Kustomize:
    # kustomize:
    #   images:
    #   - registry.company.com/payment-service:v2.1.0
  destination:
    server: https://kubernetes.default.svc  # same cluster
    # server: https://prod-cluster.company.com:6443  # remote cluster
    namespace: production
  syncPolicy:
    automated:
      prune: true       # delete resources removed from Git
      selfHeal: true    # re-sync if cluster drifts from Git
    syncOptions:
    - CreateNamespace=true     # create namespace if missing
    - PrunePropagationPolicy=foreground
    - ApplyOutOfSyncOnly=true  # only apply changed resources (faster)
    retry:
      limit: 5
      backoff:
        duration: 5s
        maxDuration: 3m
```

### App of Apps Pattern (Manage Many Apps with One)

```yaml
# One "root" Application manages all other Applications
# The "root" app syncs the /argo-apps directory which contains Application YAMLs
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-production
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/company/k8s-manifests
    path: argo-apps/production    # directory of Application YAMLs
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Essential Argo CD CLI Commands

```bash
# List all apps
argocd app list

# Sync an application (deploy from Git now)
argocd app sync payment-service-production

# Check sync status
argocd app get payment-service-production

# Wait for sync to complete
argocd app wait payment-service-production --sync --health

# Force refresh (re-check git without waiting for poll)
argocd app get payment-service-production --refresh

# Rollback to previous version
argocd app history payment-service-production
argocd app rollback payment-service-production <revision-id>

# Override image for a release (then push the real change to Git)
argocd app set payment-service-production \
  --kustomize-image registry.company.com/payment-service=v2.2.0
```

---

## Part 2: Argo Rollouts — Safe Progressive Delivery

### What Is Progressive Delivery?

Traditional Kubernetes rolling updates: replace 1 old pod with 1 new pod, repeat. If the new pods are broken, 50% of traffic hits broken pods before you notice.

**Progressive delivery:** Route 5% of traffic to new version. Watch metrics. If error rate stays low → route 20% → 50% → 100%. If error rate spikes → instant rollback. This is **canary deployment**.

**Blue-green deployment:** Run old version (blue) and new version (green) simultaneously. When green is ready, switch 100% of traffic at once. Easy instant rollback.

### Installing Argo Rollouts

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Install kubectl plugin
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
sudo install -o root -g root -m 0755 kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
```

### Canary Deployment

```yaml
# Replace your Deployment with a Rollout
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: payment-service
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
      - name: payment-service
        image: registry.company.com/payment-service:v2.1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
  strategy:
    canary:
      # Analysis: check metrics before proceeding
      analysis:
        startingStep: 2  # start analysis after step 2
        templates:
        - templateName: success-rate
        args:
        - name: service-name
          value: payment-service
      steps:
      - setWeight: 5      # 5% to canary
      - pause: {duration: 5m}     # wait 5 minutes
      - setWeight: 20     # 20% to canary
      - pause: {duration: 5m}
      - setWeight: 50     # 50% to canary
      - pause: {}         # pause indefinitely — wait for manual promotion
      - setWeight: 100    # promote to 100%
      canaryService: payment-service-canary
      stableService: payment-service-stable
      trafficRouting:
        istio:
          virtualService:
            name: payment-service-vsvc
```

```yaml
# AnalysisTemplate — defines what "success" looks like
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: production
spec:
  args:
  - name: service-name
  metrics:
  - name: success-rate
    interval: 1m
    count: 5                # run 5 times
    successCondition: result[0] >= 0.95  # 95% success rate required
    failureLimit: 2         # allow 2 failures before failing analysis
    provider:
      prometheus:
        address: http://kube-prometheus-stack-prometheus.monitoring.svc:9090
        query: |
          sum(
            rate(http_requests_total{service="{{args.service-name}}",status=~"2.."}[5m])
          )
          /
          sum(
            rate(http_requests_total{service="{{args.service-name}}"}[5m])
          )
```

### Managing Rollouts

```bash
# Watch rollout progress (live)
kubectl argo rollouts get rollout payment-service -n production --watch

# Manually promote a paused canary to next step
kubectl argo rollouts promote payment-service -n production

# Promote straight to 100% (skip remaining steps)
kubectl argo rollouts promote payment-service -n production --full

# Abort and rollback immediately
kubectl argo rollouts abort payment-service -n production

# Check rollout status
kubectl argo rollouts status payment-service -n production
```

---

## Part 3: Argo Workflows — Pipeline Execution Engine

### What Is Argo Workflows?

Argo Workflows runs **DAG-based pipelines as Kubernetes pods**. Each step in the pipeline is a container. Used for: CI/CD, ML training pipelines, data processing, batch jobs.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: build-and-deploy
spec:
  entrypoint: pipeline
  arguments:
    parameters:
    - name: image-tag
      value: "2.1.0"

  templates:
  - name: pipeline
    dag:
      tasks:
      - name: unit-tests
        template: run-tests
      - name: build-image
        template: build
        dependencies: [unit-tests]    # only run after unit-tests passes
        arguments:
          parameters:
          - name: tag
            value: "{{workflow.parameters.image-tag}}"
      - name: integration-tests
        template: integration
        dependencies: [build-image]
      - name: deploy-staging
        template: deploy
        dependencies: [build-image]
        arguments:
          parameters:
          - name: environment
            value: staging
      - name: deploy-production
        template: deploy
        dependencies: [integration-tests, deploy-staging]
        arguments:
          parameters:
          - name: environment
            value: production

  - name: run-tests
    container:
      image: registry.company.com/test-runner:latest
      command: [make, test]
      resources:
        requests:
          cpu: 500m
          memory: 512Mi

  - name: build
    inputs:
      parameters:
      - name: tag
    container:
      image: gcr.io/kaniko-project/executor:latest
      args:
      - --dockerfile=/workspace/Dockerfile
      - --destination=registry.company.com/payment-service:{{inputs.parameters.tag}}
      volumeMounts:
      - name: workspace
        mountPath: /workspace

  - name: deploy
    inputs:
      parameters:
      - name: environment
    container:
      image: alpine/helm:latest
      command:
      - helm
      - upgrade
      - --install
      - payment-service
      - ./helm-chart
      - --namespace
      - "{{inputs.parameters.environment}}"
      - --values
      - "helm-chart/values-{{inputs.parameters.environment}}.yaml"
```

---

## Part 4: Argo Events — Event-Driven Triggers

Argo Events **triggers Argo Workflows** (or any K8s object) in response to events from 20+ sources.

```yaml
# EventSource: listen to a GitHub webhook
apiVersion: argoproj.io/v1alpha1
kind: EventSource
metadata:
  name: github-event-source
spec:
  github:
    payment-service:
      owner: company
      repository: payment-service
      webhook:
        endpoint: /push
        port: "12000"
        method: POST
      events: [push]
      apiToken:
        name: github-access
        key: token

---
# Sensor: when event fires, create a Workflow
apiVersion: argoproj.io/v1alpha1
kind: Sensor
metadata:
  name: github-sensor
spec:
  dependencies:
  - name: push-event
    eventSourceName: github-event-source
    eventName: payment-service
    filters:
      data:
      - path: "body.ref"
        type: string
        value: ["refs/heads/main"]   # only trigger on main branch

  triggers:
  - template:
      name: build-and-deploy
      k8s:
        operation: create
        source:
          resource:
            apiVersion: argoproj.io/v1alpha1
            kind: Workflow
            metadata:
              generateName: build-and-deploy-
            spec:
              workflowTemplateRef:
                name: build-and-deploy-template
```

---

## 🔍 Argo CD vs Flux (the GitOps comparison)

| | Argo CD | Flux |
|---|---|---|
| **UI** | ✅ Rich web UI with app graph | CLI-only (no UI) |
| **App visualization** | ✅ See all resources, sync status, health | Only via CLI |
| **Multi-cluster** | ✅ Single Argo CD manages many clusters | ✅ Each cluster runs its own Flux |
| **Image automation** | Via Image Updater plugin | ✅ Built-in |
| **OCI support** | ✅ | ✅ |
| **Pull request preview** | Via Argo CD + plugins | Limited |
| **Learning curve** | Medium | Lower for API-only |
| **Best for** | Teams needing visibility, multiple clusters | Infrastructure teams, automation-first |

**Use Argo CD if:** Your developers and ops team need to *see* what's deployed, where, and whether it's healthy. The UI is genuinely excellent.

**Use Flux if:** You're a platform team that lives in the terminal and values simplicity, or you need built-in image automation.
