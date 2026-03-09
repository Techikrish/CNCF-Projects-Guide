# 🔀 Crossplane

> **Maturity:** 🟢 Graduated | **Category:** Infrastructure as Code (Kubernetes-Native)
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Upbound (2018)

---

## 🧠 What Is Crossplane?

Crossplane turns Kubernetes into a **universal control plane for infrastructure**. Instead of using Terraform to provision an S3 bucket, you create a Kubernetes YAML. Instead of AWS CDK for an RDS database, you apply a manifest. The Kubernetes reconciliation loop that keeps your pods running also keeps your infrastructure in the desired state.

**The mental model:** Every cloud resource (S3 bucket, RDS instance, IAM role, VPC) becomes a Kubernetes Custom Resource. `kubectl apply` provisions it. `kubectl get` shows its status. `kubectl delete` destroys it. GitOps for infrastructure — the same Argo CD or Flux that deploys your apps now also provisions your cloud resources.

---

## 🏗️ How It Works

```
Your App Team writes:
  database.yaml → Kubernetes CRD

Crossplane Providers (cloud SDKs running in K8s):
  ├── provider-aws   → calls AWS API to create RDS
  ├── provider-gcp   → calls GCP API
  ├── provider-azure → calls Azure API
  └── provider-helm  → deploys Helm charts

AWS RDS instance created, status written back to K8s object
```

**Compositions:** Platform teams define "golden path" templates. App teams consume simplified abstractions without needing to know cloud details.

---

## 🔧 Installation

```bash
helm repo add crossplane-stable https://charts.crossplane.io/stable
helm install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system \
  --create-namespace

# Install AWS Provider
cat <<EOF | kubectl apply -f -
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-aws-s3
spec:
  package: xpkg.upbound.io/upbound/provider-aws-s3:v0.47.0
EOF

# Configure AWS credentials
kubectl create secret generic aws-creds \
  --from-literal=creds="$(printf '[default]\naws_access_key_id = %s\naws_secret_access_key = %s\n' $AWS_ACCESS_KEY_ID $AWS_SECRET_ACCESS_KEY)" \
  --namespace crossplane-system

kubectl apply -f - <<EOF
apiVersion: aws.upbound.io/v1beta1
kind: ProviderConfig
metadata:
  name: default
spec:
  credentials:
    source: Secret
    secretRef:
      namespace: crossplane-system
      name: aws-creds
      key: creds
EOF
```

---

## 🔧 Provisioning Cloud Resources

### Create an S3 Bucket

```yaml
apiVersion: s3.aws.upbound.io/v1beta1
kind: Bucket
metadata:
  name: company-data-lake-2024
spec:
  forProvider:
    region: us-east-1
    tags:
      team: data-engineering
      cost-center: "1234"
  providerConfigRef:
    name: default
---
# Block all public access
apiVersion: s3.aws.upbound.io/v1beta1
kind: BucketPublicAccessBlock
metadata:
  name: company-data-lake-public-block
spec:
  forProvider:
    bucketRef:
      name: company-data-lake-2024
    blockPublicAcls: true
    blockPublicPolicy: true
    ignorePublicAcls: true
    restrictPublicBuckets: true
    region: us-east-1
```

```bash
# Check provisioning status
kubectl get bucket company-data-lake-2024
# READY=True when bucket is created in AWS

kubectl describe bucket company-data-lake-2024
# Shows full AWS resource details and any errors
```

### Create an RDS Instance

```yaml
apiVersion: rds.aws.upbound.io/v1beta1
kind: Instance
metadata:
  name: payments-postgres
spec:
  forProvider:
    region: us-east-1
    dbInstanceClass: db.t3.large
    engine: postgres
    engineVersion: "15.4"
    dbName: payments
    allocatedStorage: 100
    storageType: gp3
    multiAz: true
    autoMinorVersionUpgrade: true
    backupRetentionPeriod: 7
    deletionProtection: true
    passwordSecretRef:
      namespace: crossplane-system
      name: rds-password
      key: password
    username: payments_admin
    vpcSecurityGroupIds:
    - sg-0123456789abcdef0
```

---

## 🔧 Compositions — Platform Team Golden Paths

Platform teams define compositions that hide cloud complexity from app teams:

```yaml
# Platform team defines what "PostgreSQL" means in your org
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: postgresql-aws
spec:
  compositeTypeRef:
    apiVersion: platform.company.com/v1alpha1
    kind: PostgreSQL
  resources:
  - name: rds-instance
    base:
      apiVersion: rds.aws.upbound.io/v1beta1
      kind: Instance
      spec:
        forProvider:
          region: us-east-1
          engine: postgres
          # ... defaults ...
    patches:
    - fromFieldPath: spec.parameters.size
      toFieldPath: spec.forProvider.dbInstanceClass
      transforms:
      - type: map
        map:
          small: db.t3.medium
          medium: db.t3.large
          large: db.r5.xlarge
    - fromFieldPath: spec.parameters.storageGB
      toFieldPath: spec.forProvider.allocatedStorage
```

```yaml
# App team just writes this — no cloud knowledge needed
apiVersion: platform.company.com/v1alpha1
kind: PostgreSQL
metadata:
  name: payments-db
  namespace: production
spec:
  parameters:
    size: medium
    storageGB: 100
    version: "15"
  writeConnectionSecretToRef:
    name: payments-db-conn    # Crossplane writes connection string here
    namespace: production
```
