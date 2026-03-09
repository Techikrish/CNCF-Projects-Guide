# ⛵ Helm

> **Maturity:** 🟢 Graduated | **Category:** Package Manager for Kubernetes
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Deis (2015)

---

## 🧠 What Is Helm and Why Does It Exist?

Deploying a real application on Kubernetes is not one YAML file. It's a Deployment, a Service, a ConfigMap, a Secret, an HPA, a ServiceAccount, maybe an Ingress, maybe a ServiceMonitor for Prometheus. That's 7+ YAML files before you even consider different environments.

Now multiply that by "staging has different resource limits, production has different replica counts, and dev has different hostnames" — and you have a configuration management nightmare.

**Helm solves this with two concepts:**

1. **Charts** — A collection of YAML templates bundled together. Think of it as the `apt` package for Kubernetes. `helm install prometheus prometheus-community/kube-prometheus-stack` installs 40+ Kubernetes objects in one command.

2. **Values** — Variables you pass to the templates. Instead of editing every YAML, you maintain a `values.yaml` per environment that says "production: replicas=5, staging: replicas=1".

---

## 🏗️ How Helm Works

```
Helm Chart (like a template package)
├── Chart.yaml          (metadata: name, version, dependencies)
├── values.yaml         (default configuration values)
├── templates/
│   ├── deployment.yaml (template with {{ .Values.replicaCount }})
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── hpa.yaml
│   └── _helpers.tpl    (reusable template functions)
└── charts/             (sub-charts / dependencies)

helm install [RELEASE NAME] [CHART] --values [override-values.yaml]
     │              │                      │
     │              │                      └── your environment config
     │              └─── chart from artifact hub or local
     └─── name for this installation (e.g., "production", "staging")

Result: Kubernetes objects deployed with your values substituted in
```

### What Happens When You Install
1. Helm reads the chart templates
2. Renders them by substituting your values
3. Sends the rendered YAML to the Kubernetes API
4. Stores the release state as a Secret in the namespace (this is how `helm rollback` works)

---

## 🔧 Helm Commands — What You Actually Use

```bash
# ─── INSTALLING CHARTS FROM REPOSITORIES ─────────────────────────────────
# Add a chart repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add bitnami              https://charts.bitnami.com/bitnami
helm repo add jetstack             https://charts.jetstack.io
helm repo update                   # refresh repository index

# Search for a chart
helm search hub nginx              # search artifact hub
helm search repo nginx             # search your added repos

# Install a chart (simplest form)
helm install my-nginx bitnami/nginx --namespace web --create-namespace

# Install with custom values file
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-values.yaml

# Install with inline value overrides
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --set global.leaderElection.namespace=cert-manager

# ─── MANAGING INSTALLED RELEASES ─────────────────────────────────────────
helm list -A                              # list all releases in all namespaces
helm status prometheus -n monitoring      # status of a release
helm get values prometheus -n monitoring  # what values is it using?
helm get manifest prometheus -n monitoring  # see the actual rendered YAML

# ─── UPGRADING ────────────────────────────────────────────────────────────
# Upgrade a release (updates deployed resources to match new chart/values)
helm upgrade prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values prometheus-values.yaml \
  --version 55.7.0                        # pin to specific chart version

# Upgrade or install if not exists (idempotent — good for CI/CD)
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-values.yaml

# ─── ROLLBACK ─────────────────────────────────────────────────────────────
helm history prometheus -n monitoring     # see all releases/revisions
helm rollback prometheus 3 -n monitoring  # rollback to revision 3

# ─── UNINSTALLING ────────────────────────────────────────────────────────
helm uninstall prometheus -n monitoring   # removes all deployed resources + release history

# ─── DEBUGGING / INSPECTING ──────────────────────────────────────────────
# Render templates locally without deploying (great for debugging)
helm template prometheus prometheus-community/kube-prometheus-stack \
  --values prometheus-values.yaml \
  --namespace monitoring > rendered.yaml

# Dry run — see what would happen without doing it
helm install prometheus prometheus-community/kube-prometheus-stack \
  --dry-run --debug \
  --values prometheus-values.yaml

# Inspect chart's default values
helm show values prometheus-community/kube-prometheus-stack
helm show values prometheus-community/kube-prometheus-stack > default-values.yaml
# Then edit default-values.yaml and pass as your override
```

---

## 🔧 Writing Your Own Helm Chart

For your application, you write a chart once and reuse it across dev/staging/prod with different values.

```bash
# Create a new chart
helm create payment-service
# Creates:
# payment-service/
# ├── Chart.yaml
# ├── values.yaml
# ├── templates/
# │   ├── deployment.yaml
# │   ├── service.yaml
# │   ├── hpa.yaml
# │   ├── ingress.yaml
# │   ├── serviceaccount.yaml
# │   └── _helpers.tpl
```

### Chart.yaml
```yaml
apiVersion: v2
name: payment-service
description: Payment processing microservice
type: application
version: 1.2.0           # chart version (bump when chart logic changes)
appVersion: "2.1.0"      # the app version (for documentation)
dependencies:
- name: postgresql        # sub-chart dependency
  version: "13.x.x"
  repository: https://charts.bitnami.com/bitnami
  condition: postgresql.enabled   # only install if values.postgresql.enabled=true
```

### values.yaml (defaults)
```yaml
replicaCount: 1

image:
  repository: registry.company.com/payment-service
  pullPolicy: IfNotPresent
  tag: ""               # if empty, uses Chart.yaml appVersion

serviceAccount:
  create: true
  annotations: {}
  name: ""

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

resources:
  limits:
    cpu: "1"
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

config:
  logLevel: info
  paymentTimeoutSeconds: 30
  databasePoolSize: 10

postgresql:
  enabled: true           # install the postgresql sub-chart
  auth:
    database: payments
    username: payments
```

### templates/deployment.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "payment-service.fullname" . }}
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "payment-service.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "payment-service.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "payment-service.selectorLabels" . | nindent 8 }}
    spec:
      serviceAccountName: {{ include "payment-service.serviceAccountName" . }}
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - containerPort: {{ .Values.service.targetPort }}
        env:
        - name: LOG_LEVEL
          value: {{ .Values.config.logLevel | quote }}
        - name: PAYMENT_TIMEOUT_SECONDS
          value: {{ .Values.config.paymentTimeoutSeconds | quote }}
        {{- if .Values.postgresql.enabled }}
        - name: DATABASE_URL
          value: "postgres://{{ .Values.postgresql.auth.username }}:$(DB_PASSWORD)@{{ include "payment-service.fullname" . }}-postgresql:5432/{{ .Values.postgresql.auth.database }}"
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ include "payment-service.fullname" . }}-postgresql
              key: password
        {{- end }}
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
```

### Per-Environment Values Files

```bash
helm-chart/
├── Chart.yaml
├── values.yaml              # defaults
├── values-dev.yaml          # dev overrides
├── values-staging.yaml      # staging overrides
└── values-production.yaml   # production overrides
```

```yaml
# values-production.yaml — override only what differs from defaults
replicaCount: 5

image:
  tag: "2.1.0"      # pin production to exact version

resources:
  limits:
    cpu: "2"
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 50

config:
  logLevel: warn
  databasePoolSize: 50
```

```bash
# Deploy to different environments
helm upgrade --install payment-service ./helm-chart \
  --namespace production \
  --values helm-chart/values.yaml \
  --values helm-chart/values-production.yaml

helm upgrade --install payment-service ./helm-chart \
  --namespace staging \
  --values helm-chart/values.yaml \
  --values helm-chart/values-staging.yaml
```

---

## 🔧 Helm in CI/CD (GitHub Actions Example)

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Setup Helm
      uses: azure/setup-helm@v3
      with:
        version: '3.13.0'

    - name: Configure kubectl
      run: |
        echo "${{ secrets.KUBECONFIG }}" > kubeconfig.yaml
        echo "KUBECONFIG=$(pwd)/kubeconfig.yaml" >> $GITHUB_ENV

    - name: Deploy to staging
      run: |
        helm upgrade --install payment-service ./helm-chart \
          --namespace staging \
          --create-namespace \
          --values helm-chart/values.yaml \
          --values helm-chart/values-staging.yaml \
          --set image.tag=${{ github.sha }} \
          --wait \            # wait for rollout to complete
          --timeout 5m \      # fail if it takes more than 5 minutes
          --atomic             # rollback automatically if deploy fails

    - name: Run smoke tests
      run: ./scripts/smoke-tests.sh staging

    - name: Deploy to production
      run: |
        helm upgrade --install payment-service ./helm-chart \
          --namespace production \
          --values helm-chart/values.yaml \
          --values helm-chart/values-production.yaml \
          --set image.tag=${{ github.sha }} \
          --wait --timeout 10m --atomic
```

---

## 🛑 Common Mistakes

**Using `--set` for everything in CI/CD:** Gets messy fast. Use a values file and only use `--set` for dynamic values like image tags.

**Not using `--atomic`:** If a deployment fails, `helm upgrade` without `--atomic` leaves things in a broken state. `--atomic` automatically rolls back on failure.

**Not version-pinning charts:** `helm upgrade` without `--version` will grab the latest chart version, which may have breaking changes. Pin it: `--version 55.7.0`.

**Not checking rendered output before applying:** Always run `helm template` first to see what the actual YAML will look like, especially after changing values.

**Storing secrets in values files:** Never put passwords in values.yaml. Use ExternalSecrets Operator, Vault, or pass secrets via CI/CD environment variables with `--set secret.password=$DB_PASSWORD`.
