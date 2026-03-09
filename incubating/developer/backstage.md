# 🎭 Backstage

> **Maturity:** 🟡 Incubating | **Category:** Internal Developer Platform
> **Language:** TypeScript/Node.js | **License:** Apache 2.0 | **Created by:** Spotify (2016)

---

## 🧠 What Is Backstage and Why Does Engineering Org Size Matter?

When you have 10 engineers, everyone knows where every service lives, who owns it, and how to run it. When you have 500 engineers and 300 microservices, nobody knows. You spend 2 hours finding where a service's CI pipeline is, who to ask about its API, and why it's alerting.

Backstage is an **Internal Developer Platform** that solves the organizational knowledge problem. It's a centralized portal where engineers can:

- **Discover services:** See every service, who owns it, its health, its deployment status
- **Access documentation:** All docs (from anywhere — Confluence, GitHub, Notion) in one place via TechDocs
- **Create new services:** Software templates generate new repos with best practices baked in
- **Manage infrastructure:** View cloud resources, Kubernetes workloads, databases — without knowing which AWS account or cluster they're in

Backstage is a **framework** — Spotify open-sourced the skeleton, and you build/install plugins to add functionality. 200+ community plugins exist.

---

## 🏗️ Core Concepts

**Service Catalog:** A central registry of all your software components, APIs, databases, teams. Each is defined by a `catalog-info.yaml` in its Git repository.

**Software Templates (Scaffolder):** Parameterized templates that create new services with your org's standards — pre-configured with CI/CD, observability, RBAC, Helm chart, Dockerfile.

**TechDocs:** Fetches `docs/` folders from repos and renders them as searchable documentation in Backstage.

**Plugins:** Extend Backstage with functionality — GitHub PRs, PagerDuty alerts, Kubernetes status, ArgoCD deployments, cost data, API explorer.

---

## 🔧 Installation

```bash
npx @backstage/create-app@latest
cd my-backstage-app

# Build and run locally
yarn dev

# Or install on Kubernetes via Helm
helm repo add backstage https://backstage.github.io/charts
helm install backstage backstage/backstage \
  --namespace backstage \
  --create-namespace \
  --values backstage-values.yaml
```

---

## 🔧 catalog-info.yaml — Registering Your Service

Every team adds a `catalog-info.yaml` to their service repo. Backstage auto-discovers them:

```yaml
# In your service repo: catalog-info.yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: payment-service
  title: Payment Service
  description: Handles all payment processing including card charging, refunds, and reconciliation
  tags:
  - payments
  - pci-dss
  - critical
  annotations:
    # Links to other systems — these power the plugins
    github.com/project-slug: company/payment-service
    pagerduty.com/service-id: P1Z2ABC
    prometheus.io/dashboard: "https://grafana.company.com/d/payment-service"
    argocd/app-name: payment-service-production
    backstage.io/techdocs-ref: dir:.
    kubernetes.io/label-selector: "app=payment-service"
  links:
  - url: https://wiki.company.com/payments
    title: Team Wiki
  - url: https://runbook.company.com/payment-service
    title: Runbook
spec:
  type: service
  lifecycle: production          # production | experimental | deprecated
  owner: team-payments           # team that owns this
  system: checkout-system        # logical system this belongs to
  dependsOn:
  - component:postgres-payments  # depends on this component
  - resource:aws-sqs-payments    # depends on this resource
  providesApis:
  - payment-api                  # which APIs does this expose

---
# Register the API definition
apiVersion: backstage.io/v1alpha1
kind: API
metadata:
  name: payment-api
  description: Payment processing API
spec:
  type: openapi
  lifecycle: production
  owner: team-payments
  definition:
    $text: ./openapi.yaml    # or URL to your API spec
```

---

## 🔧 Software Templates (Scaffolder)

```yaml
# template.yaml — "Create a new microservice"
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: create-microservice
  title: Create a Microservice
  description: Creates a new production-ready microservice with CI/CD, observability, and Helm chart
  tags: [go, microservice]
spec:
  owner: platform-team
  type: service
  parameters:
  - title: Service Details
    required: [serviceName, team, language]
    properties:
      serviceName:
        title: Service Name
        type: string
        pattern: "^[a-z][a-z0-9-]{2,30}$"
      team:
        title: Owning Team
        type: string
        ui:field: OwnerPicker     # shows list of teams from Backstage catalog
      language:
        title: Language
        type: string
        enum: [go, python, java, nodejs]
      hasDatabase:
        title: Needs a database?
        type: boolean
        default: false

  steps:
  - id: fetch-template
    name: Fetch Base Template
    action: fetch:template
    input:
      url: ./skeleton    # template files in this directory
      values:
        serviceName: ${{ parameters.serviceName }}
        team: ${{ parameters.team }}
        language: ${{ parameters.language }}

  - id: create-repo
    name: Create GitHub Repo
    action: github:repo:create
    input:
      org: company
      repoName: ${{ parameters.serviceName }}
      defaultBranch: main

  - id: push-content
    name: Push to Repository
    action: github:repo:push
    input:
      repoUrl: github.com/company/${{ parameters.serviceName }}

  - id: register-catalog
    name: Register in Backstage Catalog
    action: catalog:register
    input:
      repoContentsUrl: ${{ steps.push-content.output.remoteUrl }}
      catalogInfoPath: /catalog-info.yaml
```

A developer fills the form → Backstage creates the repo with all files (Dockerfile, CI, Helm chart, README, catalog-info.yaml, monitoring dashboards) pre-configured for their team's standards.
