# ⚖️ Open Policy Agent (OPA) / Gatekeeper

> **Maturity:** 🟢 Graduated | **Category:** Policy Engine
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Styra (2016)

---

## 🧠 What Is OPA and Why Does It Exist?

As organizations scale Kubernetes, they need to enforce policies: "all images must come from our internal registry", "no container runs as root", "every resource must have an 'owner' label". Without a policy engine, these become manual code reviews — unreliable and slow.

OPA (Open Policy Agent) is a **general-purpose policy engine** that answers one question: **"Is this request allowed?"** You write policies in its language called **Rego**, and OPA evaluates them against incoming data to return allow/deny decisions.

In Kubernetes, OPA runs as an **Admission Webhook** via **Gatekeeper** — every create/update request to the Kubernetes API gets sent to OPA before it's accepted. OPA evaluates your policies and either allows or denies the request.

---

## 🏗️ How OPA/Gatekeeper Works in Kubernetes

```
Developer runs: kubectl apply -f deployment.yaml
                         │
                         ▼
             Kubernetes API Server
                         │ Admission Webhook
                         ▼
                    OPA Gatekeeper
                         │ evaluates against policies
                         ▼
             Policy: "images must be from registry.company.com"
             Image in manifest: "nginx:latest" (from Docker Hub)
                         │
                         ▼
                    DENIED ✗
                    "Image must be from approved registry"
                         │
                         ▼
             Developer gets error, must fix before applying
```

---

## 🔧 Installing Gatekeeper

```bash
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml

# Or via Helm
helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
helm install gatekeeper gatekeeper/gatekeeper \
  --namespace gatekeeper-system \
  --create-namespace
```

---

## 🔧 Writing OPA Policies with Gatekeeper

Gatekeeper uses two CRDs:
1. **ConstraintTemplate** — defines the policy logic in Rego
2. **Constraint** — activates the template with specific parameters

### Example 1: Require Images From Approved Registry

```yaml
# Step 1: Define the policy logic
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: requireapprovedregistry
spec:
  crd:
    spec:
      names:
        kind: RequireApprovedRegistry
      validation:
        openAPIV3Schema:
          type: object
          properties:
            approvedRegistries:
              type: array
              items:
                type: string
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package requireapprovedregistry

      violation[{"msg": msg}] {
        # For each container in the pod
        container := input.review.object.spec.containers[_]
        image := container.image

        # Check if image starts with any approved registry
        approved := input.parameters.approvedRegistries[_]
        not startswith(image, approved)

        msg := sprintf(
          "Container '%v' uses image '%v' which is not from an approved registry. Approved: %v",
          [container.name, image, input.parameters.approvedRegistries]
        )
      }

      # Also check initContainers
      violation[{"msg": msg}] {
        container := input.review.object.spec.initContainers[_]
        image := container.image
        approved := input.parameters.approvedRegistries[_]
        not startswith(image, approved)
        msg := sprintf("InitContainer '%v' image '%v' is not from an approved registry", [container.name, image])
      }
```

```yaml
# Step 2: Apply the policy to specific namespaces
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: RequireApprovedRegistry
metadata:
  name: require-approved-registry-production
spec:
  enforcementAction: deny    # deny = block the request; warn = allow but warn
  match:
    kinds:
    - apiGroups: [apps]
      kinds: [Deployment, DaemonSet, StatefulSet]
    namespaces: [production, staging]     # only enforce in these namespaces
    excludedNamespaces: [kube-system]     # never enforce in kube-system
  parameters:
    approvedRegistries:
    - "registry.company.com/"
    - "gcr.io/company-project/"
```

### Example 2: Require Resource Limits

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: requireresourcelimits
spec:
  crd:
    spec:
      names:
        kind: RequireResourceLimits
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package requireresourcelimits

      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.resources.limits.memory
        msg := sprintf("Container '%v' is missing memory limit", [container.name])
      }

      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.resources.limits.cpu
        msg := sprintf("Container '%v' is missing CPU limit", [container.name])
      }

      violation[{"msg": msg}] {
        container := input.review.object.spec.containers[_]
        not container.resources.requests.memory
        msg := sprintf("Container '%v' is missing memory request", [container.name])
      }
```

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: RequireResourceLimits
metadata:
  name: require-resource-limits
spec:
  enforcementAction: deny
  match:
    kinds:
    - apiGroups: [apps]
      kinds: [Deployment, DaemonSet, StatefulSet]
    namespaces: [production]
```

### Example 3: Require Labels (Team Ownership)

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: requirelabels
spec:
  crd:
    spec:
      names:
        kind: RequireLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package requirelabels

      violation[{"msg": msg}] {
        required := input.parameters.labels[_]
        not input.review.object.metadata.labels[required]
        msg := sprintf("Resource is missing required label: %v", [required])
      }
```

```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: RequireLabels
metadata:
  name: require-ownership-labels
spec:
  enforcementAction: deny
  match:
    kinds:
    - apiGroups: [apps]
      kinds: [Deployment]
    namespaces: [production, staging]
  parameters:
    labels: ["team", "environment", "cost-center"]
```

---

## 📊 Audit Mode — Find Existing Violations

```yaml
# Use "warn" or "dryrun" to find violations without blocking
spec:
  enforcementAction: dryrun  # logs violations but doesn't block
```

```bash
# Check existing violations in the cluster
kubectl get constraints
kubectl describe requireapprovedregistry require-approved-registry-production
# Shows: totalViolations and a list of violating resources
```

---

## 💡 OPA vs Kyverno — When to Use Which

| | OPA/Gatekeeper | Kyverno |
|---|---|---|
| **Policy language** | Rego (custom language) | YAML (K8s-native) |
| **Learning curve** | High — Rego is unique | Low — YAML you already know |
| **Mutation** | ✅ Requires separate webhook | ✅ Built-in with policies |
| **Image verification** | ❌ | ✅ Cosign integration |
| **Generate resources** | ❌ | ✅ Auto-create NetworkPolicies |
| **Non-K8s policies** | ✅ Works for any system | ❌ K8s only |
| **Policy library** | Growing | ✅ Large community library |
| **Best for** | Complex logic, multi-system, if you need Rego | K8s-only, fast adoption |

**General guidance:** If your team is new to policy, start with Kyverno. If you need to enforce policies across Kubernetes AND Terraform AND APIs AND CI/CD, use OPA (it's language-agnostic).
