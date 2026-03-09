# 🎛️ Dapr

> **Maturity:** 🟢 Graduated | **Category:** Distributed Application Runtime
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Microsoft (2019)

---

## 🧠 What Is Dapr?

Building distributed applications means your code needs to handle: service invocation (HTTP/gRPC), pub/sub messaging, state management, secret access, bindings (send email, write to S3), distributed transactions. Each of these requires your app to know about the specific technology (Kafka, Redis, Vault, etc.) and handle retries, serialization, and circuit breaking.

Dapr provides **portable, event-driven building blocks for distributed applications** as a sidecar. Your app calls Dapr's HTTP/gRPC API on localhost. Dapr handles the translation to Kafka, Redis, Vault, or any other backend. Swap backends without changing application code.

---

## 🏗️ Dapr Sidecar Pattern

```
Your App Container                     Dapr Sidecar
┌──────────────────┐                  ┌──────────────────────────────────┐
│                  │                  │                                  │
│  POST localhost: │──────────────►   │  Building Block APIs:            │
│   3500/v1.0/      │                  │  ├── Service Invocation           │
│  invoke/...      │                  │  ├── Pub/Sub                      │
│                  │                  │  ├── State Management             │
│                  │                  │  ├── Secrets API                  │
│                  │                  │  ├── Bindings                     │
│                  │                  │  └── Distributed Lock             │
└──────────────────┘                  └──────────────────────────────────┘
                                                    │
                              ┌─────────────────────┤
                              │                     │
                         Kafka/RabbitMQ          Redis/DynamoDB
                         (pub/sub)               (state store)
```

---

## 🔧 Installation

```bash
# Install Dapr CLI
wget -q https://raw.githubusercontent.com/dapr/cli/master/install/install.sh -O - | /bin/bash

# Install Dapr on Kubernetes
dapr init --kubernetes --wait

# Verify
dapr status --kubernetes
```

---

## 🔧 Enabling Dapr for Your App

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  template:
    metadata:
      annotations:
        dapr.io/enabled: "true"             # inject Dapr sidecar
        dapr.io/app-id: "payment-service"   # app identifier
        dapr.io/app-port: "8080"            # your app's port
        dapr.io/log-level: "info"
```

---

## 🔧 Using Dapr Building Blocks

### Pub/Sub (App publishes events, doesn't know about Kafka)

```yaml
# Component: configure backend (Kafka)
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: payment-events
  namespace: production
spec:
  type: pubsub.kafka
  version: v1
  metadata:
  - name: brokers
    value: "kafka.messaging.svc:9092"
  - name: consumerGroup
    value: payment-consumers
```

```go
// Your Go app publishes to a topic — doesn't know about Kafka
resp, err := http.Post(
    "http://localhost:3500/v1.0/publish/payment-events/order-completed",
    "application/json",
    body,
)
// Dapr publishes to Kafka. If you switch to RabbitMQ, change the Component YAML — not this code.

// Subscribe: Dapr calls your HTTP endpoint when a message arrives
// POST /order-completed is called by Dapr with the message body
```

### State Management (App uses key-value store, doesn't know about Redis)

```go
// Save state
http.Post("http://localhost:3500/v1.0/state/statestore",
    "application/json",
    `[{"key": "order-123", "value": {"status": "processing"}}]`)

// Get state
resp, _ := http.Get("http://localhost:3500/v1.0/state/statestore/order-123")

// Switch from Redis to DynamoDB: change the Component YAML — app code unchanged
```

### Secrets API (App doesn't call Vault directly)

```go
// Get secret from whatever secret store is configured
resp, _ := http.Get("http://localhost:3500/v1.0/secrets/vault/db-password")
// Returns: {"db-password": "super-secret-value"}
// Dapr fetches from Vault, AWS Secrets Manager, or Kubernetes secrets
// Depending on your Component configuration
```

---

## 💡 Dapr vs Direct SDK (Kafka SDK, Redis SDK)

**Use Dapr if:** You want application portability across different backends, or you're building many microservices that all need the same distributed patterns.

**Skip Dapr if:** You're deeply invested in a specific stack (Kafka-specific features, Redis-specific data structures) and portability isn't a goal. The extra sidecar (2 containers per pod) adds overhead.
