# 🔍 Jaeger

> **Maturity:** 🟢 Graduated | **Category:** Distributed Tracing
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Uber Technologies (2015)

---

## 🧠 What Is Distributed Tracing and Why Do You Need It?

A user clicks "Buy Now". The request hits your API gateway → auth service → inventory service → payment service → notification service. The response is slow. Which service caused it?

With just logs and metrics, you see "payment-service had high latency at 14:32" — but you don't know if the slowness was in payment-service itself or it was waiting on a downstream database call. You have to manually correlate log timestamps across 5 services.

**Distributed tracing gives you the full picture.** Every request gets a unique `trace-id`. As the request flows through services, each service creates a `span` — a record of "I handled this request from time X to time Y, calling these services". Jaeger collects all spans and reconstructs the full call tree — a **trace waterfall** that shows exactly where time was spent.

---

## 🏗️ Core Concepts

```
User Request → API Gateway → Auth → Payment → Database
                                          └→ Stripe API

Trace (trace-id: abc123):
├── [span] API Gateway: 450ms total
│   ├── [span] Auth Service: 12ms
│   └── [span] Payment Service: 435ms
│       ├── [span] Database query: 8ms
│       └── [span] Stripe API call: 425ms ← HERE IS YOUR LATENCY
```

**Trace:** The complete journey of one request across all services.

**Span:** One operation in the trace (one service handling the request, one DB call, one HTTP call).

**Context Propagation:** The `trace-id` and `span-id` are passed between services via HTTP headers (`traceparent` in W3C standard, `X-B3-TraceId` in B3/Zipkin format). Every service in the call chain adds its span to the same trace.

---

## 🔧 Installation (Production Setup with Elasticsearch)

```bash
# Install Jaeger Operator
kubectl create namespace observability
kubectl apply -f https://github.com/jaegertracing/jaeger-operator/releases/download/v1.52.0/jaeger-operator.yaml -n observability

# Production Jaeger instance with Elasticsearch backend
cat << 'EOF' | kubectl apply -f -
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: jaeger-production
  namespace: observability
spec:
  strategy: production    # uses separate collector/query/storage components
  storage:
    type: elasticsearch
    options:
      es:
        server-urls: https://elasticsearch.logging.svc:9200
        index-prefix: jaeger
        tls:
          ca: /es/certificates/ca.crt
    secretName: jaeger-elasticsearch-creds
  collector:
    replicas: 3
    resources:
      limits:
        cpu: "1"
        memory: 512Mi
  query:
    replicas: 2
    options:
      query:
        base-path: /jaeger
  ingress:
    enabled: true
    hosts:
    - jaeger.company.com
EOF
```

**For smaller setups (dev/staging):** Use `allInOne` strategy — runs everything in one pod with in-memory storage.

---

## 🔧 Instrumenting Applications with OpenTelemetry

The best practice in 2024+ is to use OpenTelemetry SDK and export to Jaeger via OTLP. Don't use the old Jaeger client SDKs.

```yaml
# Configure OTel Collector to forward traces to Jaeger
# (in your OTel Collector config)
exporters:
  otlp/jaeger:
    endpoint: jaeger-collector.observability.svc:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/jaeger]
```

For auto-instrumentation with OTel Operator (no code changes needed):
```yaml
# Just add this annotation to your deployment
annotations:
  instrumentation.opentelemetry.io/inject-java: "true"    # Java
  instrumentation.opentelemetry.io/inject-python: "true"  # Python
  instrumentation.opentelemetry.io/inject-nodejs: "true"  # Node.js
```

---

## 🔧 Reading Traces — What to Look For

When a user reports "checkout was slow at 14:32", you:

```bash
# Port-forward Jaeger UI
kubectl port-forward svc/jaeger-query -n observability 16686:16686

# Or if deployed with Ingress, visit:
# https://jaeger.company.com
```

1. **Search by service + time range:** Select "payment-service", set time to around 14:32
2. **Filter by slow traces:** Set minimum duration to "1s" to see only slow traces
3. **Click a trace:** See the waterfall with all spans
4. **Identify the bottleneck:** The longest bar is where time was spent
5. **Click a span:** See tags/attributes attached to that span (SQL query, HTTP URL, error details)

**When you see traces with high latency:**
- **Wide span for DB call:** Query is slow — check the SQL query in span tags, look for missing indexes
- **Wide span for external API:** The third-party API (Stripe, SendGrid) is slow — add a circuit breaker
- **Many small DB spans:** N+1 query problem — one DB call per item in a loop — batch the queries
- **Long time between spans:** Network latency between services — check if they're in the same zone

---

## 📊 Sampling — Not Storing Every Trace

In production with high traffic, you don't need to store every trace — just a representative sample plus all error traces.

```yaml
# Tail-based sampling in OTel Collector:
# Decide what to keep AFTER seeing the full trace (can keep all errors + sample success)
processors:
  tail_sampling:
    decision_wait: 10s      # wait 10s to see full trace before deciding
    policies:
    - name: keep-errors
      type: status_code
      status_code:
        status_codes: [ERROR]    # always keep error traces
    - name: keep-slow-traces
      type: latency
      latency:
        threshold_ms: 500        # keep traces slower than 500ms
    - name: sample-normal
      type: probabilistic
      probabilistic:
        sampling_percentage: 10  # keep 10% of all other traces
```

---

## 🔍 Jaeger vs Zipkin vs Tempo

| | Jaeger | Zipkin | Grafana Tempo |
|---|---|---|---|
| **Storage backends** | Elasticsearch, Cassandra, Badger | MySQL, Elasticsearch, Cassandra | Object storage (S3) |
| **K8s-native** | ✅ Operator | ❌ | ✅ |
| **UI** | ✅ Built-in | ✅ Built-in | Via Grafana |
| **Grafana integration** | ✅ Plugin | ✅ Plugin | ✅ Native |
| **Cost at scale** | Elasticsearch $$ | Elasticsearch $$ | S3 cheapest |
| **Best for** | Kubernetes, full-featured | Simple, battle-tested | Cost-efficient, Grafana-centric |

**Use Jaeger if:** You want a dedicated tracing UI and are comfortable running Elasticsearch.

**Use Grafana Tempo if:** You already have Grafana and want cheap trace storage on S3, and are OK using Grafana as the trace UI.
