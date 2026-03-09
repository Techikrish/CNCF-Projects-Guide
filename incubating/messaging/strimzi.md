# 📨 Strimzi

> **Maturity:** 🟡 Incubating | **Category:** Kafka on Kubernetes
> **Language:** Java/Go | **License:** Apache 2.0 | **Created by:** Red Hat

---

## 🧠 What Is Strimzi?

Strimzi is a **Kubernetes operator for Apache Kafka**. Running Kafka properly is hard — you need to manage ZooKeeper (or KRaft), broker configuration, topic management, user authentication, TLS, rolling upgrades, and disk management. Strimzi wraps all of this in CRDs and handles it for you.

With Strimzi, you manage Kafka the Kubernetes way: `kubectl apply -f kafka-cluster.yaml` creates a Kafka cluster. `kubectl apply -f kafka-topic.yaml` creates a topic.

---

## 🔧 Installation

```bash
kubectl create namespace kafka
kubectl apply -f https://strimzi.io/install/latest?namespace=kafka -n kafka
```

---

## 🔧 Create a Kafka Cluster

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: production-kafka
  namespace: kafka
spec:
  kafka:
    replicas: 3
    version: 3.6.0
    listeners:
    - name: plain
      port: 9092
      type: internal
      tls: false
    - name: tls
      port: 9093
      type: internal
      tls: true
    - name: external
      port: 9094
      type: loadbalancer    # or nodeport, ingress
      tls: true
    config:
      default.replication.factor: 3
      min.insync.replicas: 2
      auto.create.topics.enable: "false"    # don't allow auto topic creation
      log.retention.hours: 168              # 7 days retention
    storage:
      type: persistent-claim
      size: 500Gi
      class: fast-ssd
    resources:
      limits:
        cpu: "4"
        memory: 8Gi
      requests:
        cpu: "2"
        memory: 4Gi
  zookeeper:
    replicas: 3
    storage:
      type: persistent-claim
      size: 50Gi
      class: fast-ssd
  entityOperator:
    topicOperator: {}    # manages KafkaTopic CRDs
    userOperator: {}     # manages KafkaUser CRDs
```

---

## 🔧 Creating Topics and Users

```yaml
# Topic
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: payment-events
  namespace: kafka
  labels:
    strimzi.io/cluster: production-kafka
spec:
  partitions: 12
  replicas: 3
  config:
    retention.ms: "604800000"    # 7 days
    segment.bytes: "1073741824"  # 1GB segments
    min.insync.replicas: "2"
    compression.type: lz4

---
# User with ACLs
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaUser
metadata:
  name: payment-service
  namespace: kafka
  labels:
    strimzi.io/cluster: production-kafka
spec:
  authentication:
    type: tls
  authorization:
    type: simple
    acls:
    - resource:
        type: topic
        name: payment-events
        patternType: literal
      operations: [Read, Write, Describe]
    - resource:
        type: group
        name: payment-consumers
        patternType: literal
      operations: [Read]
```

---

## 🔧 Kafka Monitoring

Strimzi exposes JMX metrics. With Prometheus:

```yaml
# Enable JMX exporter in Kafka CR
spec:
  kafka:
    metricsConfig:
      type: jmxPrometheusExporter
      valueFrom:
        configMapKeyRef:
          name: kafka-metrics-config
          key: kafka-metrics-config.yml
```

Key metrics to alert on:
```promql
# Under-replicated partitions (should be 0 in healthy cluster)
kafka_server_replicamanager_underreplicatedpartitions > 0

# Consumer lag by group
kafka_consumergroup_lag > 10000

# Broker count (should equal replicas)
count(kafka_server_replicamanager_leadercount) < 3
```
