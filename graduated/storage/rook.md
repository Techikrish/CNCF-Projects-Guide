# 🪨 Rook

> **Maturity:** 🟢 Graduated | **Category:** Cloud-Native Storage Operator
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Quantum Corporation (2016)

---

## 🧠 What Is Rook?

Rook is a **Kubernetes operator for storage systems**, primarily Ceph. Ceph is a battle-tested distributed storage system that provides block storage (like EBS), file storage (like NFS/EFS), and object storage (like S3) — all from the same storage cluster.

Without Rook, setting up Ceph requires running dozens of daemons on many nodes with complex configuration. Rook wraps all of this in Kubernetes CRDs — you describe your desired storage cluster and Rook handles provisioning, configuration, management, scaling, and failover.

**When to use Rook/Ceph:** When you're running on bare metal or need storage that isn't tied to a cloud provider. On AWS/GCP/Azure you'd use their managed storage (EBS, GCS, Azure Disk).

---

## 🔧 Installation

```bash
# Install Rook Operator
kubectl apply -f https://raw.githubusercontent.com/rook/rook/master/deploy/examples/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/rook/rook/master/deploy/examples/common.yaml
kubectl apply -f https://raw.githubusercontent.com/rook/rook/master/deploy/examples/operator.yaml
```

---

## 🔧 Create a Ceph Cluster

```yaml
# CephCluster CRD — Rook reads this and creates the Ceph cluster
apiVersion: ceph.rook.io/v1
kind: CephCluster
metadata:
  name: rook-ceph
  namespace: rook-ceph
spec:
  dataDirHostPath: /var/lib/rook
  mon:
    count: 3              # 3 monitors for quorum
    allowMultiplePerNode: false
  mgr:
    count: 2
  dashboard:
    enabled: true         # Ceph web dashboard
  storage:
    useAllNodes: true
    useAllDevices: true   # use ALL available block devices
    # OR specify exactly which devices:
    # nodes:
    # - name: node1
    #   devices:
    #   - name: sdb
    #   - name: sdc
  resources:
    osd:                  # Object Storage Daemon (one per disk)
      limits:
        cpu: "2"
        memory: 4Gi
```

---

## 🔧 Storage Classes

```yaml
# Block storage (RWO — ReadWriteOnce, like EBS)
apiVersion: ceph.rook.io/v1
kind: CephBlockPool
metadata:
  name: replicapool
  namespace: rook-ceph
spec:
  replicated:
    size: 3    # 3 copies of data across 3 nodes

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: rook-ceph-block
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: replicapool
  imageFormat: "2"
  imageFeatures: layering
reclaimPolicy: Retain
allowVolumeExpansion: true

# Now use it in a StatefulSet:
# storageClassName: rook-ceph-block
```

```yaml
# Object storage (S3-compatible API)
apiVersion: ceph.rook.io/v1
kind: CephObjectStore
metadata:
  name: my-store
  namespace: rook-ceph
spec:
  metadataPool:
    replicated:
      size: 3
  dataPool:
    replicated:
      size: 3
  gateway:
    port: 80
    instances: 2

# Access via: http://rook-ceph-rgw-my-store.rook-ceph.svc/
# Compatible with AWS S3 SDK — use as on-prem S3
```

---

## 📊 Monitoring Rook/Ceph

```bash
# Check cluster health
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph df

# Rook provides Prometheus metrics — install Ceph dashboard:
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph dashboard get-login-credentials
kubectl port-forward svc/rook-ceph-mgr-dashboard -n rook-ceph 7000:7000
```
