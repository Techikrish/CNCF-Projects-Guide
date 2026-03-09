# 🗄️ etcd

> **Maturity:** 🟢 Graduated | **Category:** Distributed Key-Value Store
> **Language:** Go | **License:** Apache 2.0 | **Created by:** CoreOS (2013)

---

## 🧠 What Is etcd and Why Does It Matter to You as an SRE?

etcd is the **database of Kubernetes**. Every Deployment, Pod, Secret, ConfigMap, ServiceAccount, and custom resource you create is stored in etcd. If etcd is unavailable, the Kubernetes API server returns errors. If etcd data is corrupted or lost, your cluster is gone.

As an SRE, you might not interact with etcd directly most days — but you need to understand it because:
1. **etcd is the single point of failure** for your control plane (mitigated by running 3 nodes)
2. **etcd backup = cluster backup** — if you need to restore a cluster, you restore etcd
3. **etcd performance directly affects API server performance** — slow etcd = slow kubectl
4. **etcd has hard resource requirements** — it needs fast disk (SSD), enough memory, and low latency between nodes

etcd is also used independently by many distributed systems (etcd originated outside Kubernetes, and many systems embed it or run it as a standalone store).

---

## 🏗️ How etcd Works

etcd uses the **Raft consensus algorithm** to maintain consistency across a cluster of nodes:

```
etcd cluster (3 nodes for HA, 5 for higher fault tolerance)

  Node 1 (Leader)   Node 2 (Follower)   Node 3 (Follower)
  ┌────────────┐    ┌────────────┐      ┌────────────┐
  │  etcd      │    │  etcd      │      │  etcd      │
  │  (leader)  │◄──►│ (follower) │◄────►│ (follower) │
  └─────┬──────┘    └────────────┘      └────────────┘
        │
        │ Write: "I accept this write"
        │ Forwards to followers for consensus
        │ 2/3 must acknowledge before confirming
        ▼
   K8s API Server writes here

Reads: any node
Writes: always go through leader
```

**Quorum:** etcd requires a majority (quorum) to accept writes. With 3 nodes, you need 2 healthy. With 5 nodes, you need 3. **This is why you never run 2 etcd nodes** — if one fails, you have no quorum.

| Cluster Size | Fault Tolerance | Quorum Required |
|---|---|---|
| 1 | 0 nodes | 1 |
| 3 | 1 node | 2 |
| 5 | 2 nodes | 3 |
| 7 | 3 nodes | 4 |

---

## 🔧 etcd Operations for SREs

### Connecting to etcd (in a Kubernetes cluster)

```bash
# Get etcd credentials from the control plane node
# etcd client certs are usually at:
ETCD_CERT=/etc/kubernetes/pki/etcd/server.crt
ETCD_KEY=/etc/kubernetes/pki/etcd/server.key
ETCD_CA=/etc/kubernetes/pki/etcd/ca.crt
ETCD_EP=https://127.0.0.1:2379

# Check cluster health
etcdctl --endpoints=$ETCD_EP \
  --cacert=$ETCD_CA \
  --cert=$ETCD_CERT \
  --key=$ETCD_KEY \
  endpoint health

# Check cluster status (which node is leader, etc.)
etcdctl --endpoints=$ETCD_EP \
  --cacert=$ETCD_CA \
  --cert=$ETCD_CERT \
  --key=$ETCD_KEY \
  endpoint status --write-out=table

# Check member list
etcdctl --endpoints=$ETCD_EP \
  --cacert=$ETCD_CA \
  --cert=$ETCD_CERT \
  --key=$ETCD_KEY \
  member list --write-out=table
```

### Backup etcd (Critical — Do This Daily)

```bash
#!/bin/bash
# Run this on a control plane node (or in a CronJob)

ETCD_CERT=/etc/kubernetes/pki/etcd/server.crt
ETCD_KEY=/etc/kubernetes/pki/etcd/server.key
ETCD_CA=/etc/kubernetes/pki/etcd/ca.crt
BACKUP_DIR=/var/backups/etcd
BACKUP_FILE="$BACKUP_DIR/etcd-snapshot-$(date +%Y%m%d-%H%M%S).db"

mkdir -p $BACKUP_DIR

# Take snapshot
ETCDCTL_API=3 etcdctl snapshot save $BACKUP_FILE \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=$ETCD_CA \
  --cert=$ETCD_CERT \
  --key=$ETCD_KEY

# Verify snapshot
ETCDCTL_API=3 etcdctl snapshot status $BACKUP_FILE --write-out=table

# Compress and upload to S3
gzip $BACKUP_FILE
aws s3 cp ${BACKUP_FILE}.gz s3://company-etcd-backups/

# Keep only last 7 days locally
find $BACKUP_DIR -name "*.db.gz" -mtime +7 -delete

echo "Backup complete: ${BACKUP_FILE}.gz"
```

### Restore etcd from Backup

```bash
# DANGER: Only do this when cluster is down / control plane is broken
# Do this on ALL control plane nodes

# 1. Stop API server and etcd on all control plane nodes
systemctl stop kubelet      # this stops the static pods including etcd

# 2. Restore from snapshot (run on each control plane node)
ETCDCTL_API=3 etcdctl snapshot restore etcd-snapshot.db \
  --name infra-1 \
  --initial-cluster infra-1=https://192.168.1.10:2380,infra-2=https://192.168.1.11:2380,infra-3=https://192.168.1.12:2380 \
  --initial-cluster-token etcd-cluster-1 \
  --initial-advertise-peer-urls https://192.168.1.10:2380 \
  --data-dir /var/lib/etcd-restore

# 3. Move restored data to etcd data directory
mv /var/lib/etcd /var/lib/etcd-backup
mv /var/lib/etcd-restore /var/lib/etcd

# 4. Start etcd and kubelet
systemctl start kubelet
```

---

## 📊 Monitoring etcd

These metrics are critical to watch — etcd degradation affects the entire cluster:

```yaml
# Prometheus AlertRules for etcd
groups:
- name: etcd-critical
  rules:

  # etcd member down
  - alert: EtcdMemberDown
    expr: up{job="etcd"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "etcd member is down on {{ $labels.instance }}"

  # DB size approaching limit (default compaction at 8GB)
  - alert: EtcdDBSizeAlmostFull
    expr: etcd_mvcc_db_total_size_in_bytes / etcd_mvcc_db_total_size_in_use_in_bytes > 0.8
    for: 10m
    labels:
      severity: warning

  # High disk commit latency (should be < 25ms on SSD)
  - alert: EtcdHighFsyncDuration
    expr: histogram_quantile(0.99, rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m])) > 0.025
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "etcd fsync P99 is {{ $value }}s — disk too slow"

  # High peer roundtrip latency (should be < 150ms between nodes)
  - alert: EtcdHighNetworkPeerLatency
    expr: histogram_quantile(0.99, rate(etcd_network_peer_round_trip_time_seconds_bucket[5m])) > 0.15
    for: 10m
    labels:
      severity: warning
```

```bash
# Key metrics to watch in Grafana (etcd dashboard ID 3070)
# etcd_mvcc_db_total_size_in_bytes       — DB size (alarm at 8GB by default)
# etcd_disk_wal_fsync_duration_seconds   — Disk write latency (should be < 25ms P99)
# etcd_network_peer_round_trip_time_seconds — Network between nodes (< 150ms)
# etcd_server_leader_changes_seen_total  — How often leader changes (should be rare)
# etcd_server_proposals_failed_total     — Failed writes (should be 0)
```

---

## 🔧 etcd Defragmentation

Over time, etcd accumulates fragmented space. Defrag reclaims it. Run during maintenance windows:

```bash
# Defrag each member (never all at once!)
etcdctl defrag --endpoints=https://etcd-1:2379 --cacert=$CA --cert=$CERT --key=$KEY
etcdctl defrag --endpoints=https://etcd-2:2379 --cacert=$CA --cert=$CERT --key=$KEY
etcdctl defrag --endpoints=https://etcd-3:2379 --cacert=$CA --cert=$CERT --key=$KEY
```

---

## 🛑 etcd Anti-Patterns (What Kills etcd)

**Running etcd on spinning disks:** etcd does fsync on every write. Spinning disk fsync = 5-10ms. SSD fsync = 0.5-1ms. On HDD, your Kubernetes API is 10x slower. Always use SSD.

**Storing large objects in etcd:** etcd is not designed for large values. Kubernetes stores ConfigMaps (1MB max) there. Avoid storing binary data or large configs — use S3/object storage referenced by Kubernetes.

**Co-locating etcd with noisy neighbors:** etcd is sensitive to I/O and CPU contention. In production, run etcd on dedicated nodes or at minimum ensure no other I/O-heavy processes share the disk.

**etcd across high-latency networks:** Raft requires low-latency communication between members. Members should be in the same region (different AZs is fine, different regions is not).
