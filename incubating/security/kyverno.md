# ⚖️ Kyverno

> **Maturity:** 🟡 Incubating | **Category:** Kubernetes Policy Engine
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Nirmata

---

## 🧠 What Is Kyverno and Why Is It Easier Than OPA?

Both Kyverno and OPA/Gatekeeper enforce policies in Kubernetes. The difference: OPA uses Rego (a custom query language you need to learn), while Kyverno uses **plain YAML with familiar Kubernetes patterns**. A Kubernetes engineer can write a Kyverno policy in 5 minutes without learning a new language.

Kyverno also does something OPA cannot out of the box: **mutation** (auto-fix resources before they're created) and **resource generation** (auto-create related resources). For example: every new Namespace automatically gets a default NetworkPolicy, LimitRange, and ResourceQuota — created by Kyverno, no manual work required.

---

## 🏗️ What Kyverno Can Do

| Operation | Description | Example |
|---|---|---|
| **Validate** | Block resources that violate policy | "Reject pods without resource limits" |
| **Mutate** | Auto-fix resources on admission | "Add default labels to all pods" |
| **Generate** | Create resources when others are created | "Create NetworkPolicy when Namespace is created" |
| **Verify Images** | Require signed container images | "Block images not signed with Cosign" |
| **Cleanup** | Auto-delete old resources | "Delete completed Jobs after 7 days" |

---

## 🔧 Installation

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --create-namespace \
  --set replicaCount=3              # 3 replicas for HA
```

---

## 🔧 Validate Policies — Block Non-Compliant Resources

### Require Resource Limits on All Containers
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
  annotations:
    policies.kyverno.io/title: Require Resource Limits
    policies.kyverno.io/description: >-
      Every container must have CPU and memory limits set to prevent
      a single pod from consuming all node resources.
spec:
  validationFailureAction: Enforce    # Enforce=block, Audit=allow but report
  background: true                    # scan existing resources too
  rules:
  - name: check-container-limits
    match:
      any:
      - resources:
          kinds: [Pod]
          namespaces: [production, staging]
    exclude:
      any:
      - resources:
          namespaces: [kube-system, monitoring]   # never enforce in system namespaces
    validate:
      message: "CPU and memory limits are required for all containers."
      pattern:
        spec:
          containers:
          - name: "*"
            resources:
              limits:
                memory: "?*"    # ?* = must be present and non-empty
                cpu: "?*"
          initContainers:
          - name: "*"
            resources:
              limits:
                memory: "?*"
                cpu: "?*"
```

### Require Specific Labels
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-ownership-labels
spec:
  validationFailureAction: Enforce
  rules:
  - name: check-labels
    match:
      any:
      - resources:
          kinds: [Deployment, StatefulSet, DaemonSet]
          namespaces: [production, staging]
    validate:
      message: "Deployments must have 'team', 'app', and 'environment' labels."
      pattern:
        metadata:
          labels:
            team: "?*"
            app: "?*"
            environment: "?*"
```

### Block Privileged Containers
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: block-privileged-containers
spec:
  validationFailureAction: Enforce
  rules:
  - name: no-privileged
    match:
      any:
      - resources:
          kinds: [Pod]
    validate:
      message: "Privileged containers are not allowed."
      deny:
        conditions:
          any:
          - key: "{{ request.object.spec.containers[].securityContext.privileged }}"
            operator: AnyIn
            value: [true]
```

---

## 🔧 Mutate Policies — Auto-Fix Resources

### Add Default Labels to All Pods
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-labels
spec:
  rules:
  - name: add-labels
    match:
      any:
      - resources:
          kinds: [Pod]
    mutate:
      patchStrategicMerge:
        metadata:
          labels:
            +(managed-by): kyverno     # + = add only if not present
            +(environment): unknown
```

### Add Resource Limits if Missing (instead of blocking)
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-default-resource-limits
spec:
  rules:
  - name: add-limits
    match:
      any:
      - resources:
          kinds: [Pod]
          namespaces: [development]     # be permissive in dev, fix for them
    mutate:
      foreach:
      - list: "request.object.spec.containers"
        patchStrategicMerge:
          spec:
            containers:
            - name: "{{ element.name }}"
              resources:
                limits:
                  +(memory): "512Mi"    # only add if not already set
                  +(cpu): "500m"
```

---

## 🔧 Generate Policies — Auto-Create Resources

### Auto-Create NetworkPolicy for Every New Namespace
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-default-network-policy
spec:
  rules:
  - name: create-default-deny-policy
    match:
      any:
      - resources:
          kinds: [Namespace]
    generate:
      apiVersion: networking.k8s.io/v1
      kind: NetworkPolicy
      name: default-deny-all
      namespace: "{{ request.object.metadata.name }}"   # in the new namespace
      synchronize: true    # if policy changes, update generated resources
      data:
        spec:
          podSelector: {}
          policyTypes: [Ingress, Egress]
```

### Auto-Create ResourceQuota for Every New Namespace
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-resource-quota
spec:
  rules:
  - name: generate-quota
    match:
      any:
      - resources:
          kinds: [Namespace]
          selector:
            matchLabels:
              team: "?*"    # only for team namespaces
    generate:
      apiVersion: v1
      kind: ResourceQuota
      name: team-quota
      namespace: "{{ request.object.metadata.name }}"
      synchronize: true
      data:
        spec:
          hard:
            requests.cpu: "10"
            requests.memory: 20Gi
            limits.cpu: "20"
            limits.memory: 40Gi
            pods: "50"
            services: "20"
```

---

## 🔧 Image Verification (Cosign Integration)

```yaml
# Block images that aren't signed with your Cosign key
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signatures
spec:
  validationFailureAction: Enforce
  rules:
  - name: verify-signature
    match:
      any:
      - resources:
          kinds: [Pod]
          namespaces: [production]
    verifyImages:
    - imageReferences:
      - "registry.company.com/*"
      attestors:
      - count: 1
        entries:
        - keys:
            publicKeys: |
              -----BEGIN PUBLIC KEY-----
              MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...
              -----END PUBLIC KEY-----
```

---

## 📊 Audit and Reporting

```bash
# Check all policy reports
kubectl get policyreport -A
kubectl get clusterpolicyreport

# Detailed report for a namespace
kubectl describe policyreport -n production

# Check which pods fail a specific policy
kubectl get policyreport -n production -o jsonpath='{.items[*].results[?(@.policy=="require-resource-limits")].resources}'
```
