# 💾 Longhorn

> **Maturity:** 🟡 Incubating | **Category:** Distributed Block Storage
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Rancher Labs

---

## 🧠 What Is Longhorn?

Longhorn is **distributed block storage for Kubernetes** that's significantly simpler to operate than Ceph/Rook. If you're on bare metal or edge environments and need persistent volumes, Longhorn turns your nodes' local disks into a replicated, highly available storage pool.

Every Longhorn volume is automatically replicated across multiple nodes. If a node dies, the volume is still accessible from the replicas on other nodes. No storage expertise required — it's managed entirely through Kubernetes CRDs and a clean web UI.

**Why Longhorn over Ceph/Rook:** Longhorn is simpler and has lower overhead for smaller clusters (3-10 nodes). Ceph is more powerful and scales to petabytes but requires more expertise and resources. For edge, K3s, or small bare-metal clusters, Longhorn is the first choice.

---

## 🔧 Installation

```bash
# Prerequisites: open-iscsi on all nodes
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/prerequisite/longhorn-iscsi-installation.yaml

# Install Longhorn
helm repo add longhorn https://charts.longhorn.io
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace \
  --set defaultSettings.defaultReplicaCount=3 \
  --set defaultSettings.backupTarget=s3://company-longhorn-backups@us-east-1/ \
  --set defaultSettings.backupTargetCredentialSecret=longhorn-s3-creds

# Access UI
kubectl port-forward svc/longhorn-frontend -n longhorn-system 8080:80
```

---

## 🔧 Using Longhorn Storage

```yaml
# StorageClass (created automatically by Longhorn)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "3"
  staleReplicaTimeout: "2880"  # 2 days
  fromBackup: ""
allowVolumeExpansion: true
reclaimPolicy: Retain

---
# PVC using Longhorn
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: production
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: longhorn
  resources:
    requests:
      storage: 50Gi
```

---

## 🔧 Backups and Snapshots

```yaml
# Schedule recurring backups to S3
apiVersion: longhorn.io/v1beta2
kind: RecurringJob
metadata:
  name: daily-backup
  namespace: longhorn-system
spec:
  cron: "0 2 * * *"    # 2 AM daily
  task: backup
  retain: 14            # keep 14 backups
  concurrency: 2

---
# Apply recurring job to a volume
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  annotations:
    recurring-job.longhorn.io/daily-backup: enabled
```

---

## 📊 Monitoring

Longhorn exposes Prometheus metrics:
```promql
# Volume space usage
longhorn_volume_usage_bytes / longhorn_volume_capacity_bytes * 100

# Degraded volumes (unhealthy)
longhorn_volume_state{state="degraded"}
```
