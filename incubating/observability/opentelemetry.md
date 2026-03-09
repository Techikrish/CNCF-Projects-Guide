# 📡 OpenTelemetry (OTel)

> **Maturity:** 🟡 Incubating | **Category:** Observability — Unified Framework
> **Language:** Multiple SDKs | **License:** Apache 2.0 | **Formed:** 2019 (merger of OpenTracing + OpenCensus)

---

## 🧠 What Is OpenTelemetry and Why Does It Exist?

Before OpenTelemetry, every observability vendor had their own SDK. You instrumented your code with Datadog's SDK, and now you're locked into Datadog. Switching to Honeycomb means re-instrumenting all your code. On top of that, two competing standards existed — OpenTracing and OpenCensus — causing fragmentation.

In 2019, OpenTracing and OpenCensus merged to create **OpenTelemetry** — the single open standard for generating, collecting, and exporting observability data. Now you instrument your code once with OTel, and you can send that data to any backend: Jaeger, Prometheus, Datadog, Honeycomb, New Relic, Grafana Tempo — without changing your application code.

**The three pillars of observability — all under one standard:**
- **Traces** — end-to-end request flows across services
- **Metrics** — numeric measurements over time
- **Logs** — structured event records (OTel correlation connects them to traces)

---

## 🏗️ How OpenTelemetry Works

```
Your Application
  ├── OTel SDK (auto-instruments frameworks, or manual instrumentation)
  │     └── Generates:
  │           ├── Traces (spans with trace-id, span-id, attributes)
  │           ├── Metrics (counters, histograms, gauges)
  │           └── Logs (correlated with trace-id)
  │
  │  OTLP (OpenTelemetry Protocol) — gRPC or HTTP
  ▼
OTel Collector (deployed as DaemonSet or Deployment)
  ├── Receivers: accept OTLP, Prometheus, Jaeger, Zipkin, FluentBit...
  ├── Processors: batch, filter, attribute transforms, tail sampling...
  └── Exporters: send to Prometheus, Jaeger, Loki, Datadog, Honeycomb...
        │
        ├─→ Prometheus   (metrics)
        ├─→ Jaeger       (traces)
        ├─→ Loki         (logs)
        └─→ Datadog/NR   (if hybrid approach)
```

**Key insight about the Collector:** Your application always sends to localhost OTLP endpoint (the Collector agent). The Collector handles everything else — batching, retrying, sending to multiple backends. If you change backends, you reconfigure the Collector, not your application.

---

## 🔧 The OTel Collector — Deployed as DaemonSet

```yaml
# DaemonSet = one Collector per node, receives OTLP from pods on that node
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: otel-collector
  namespace: observability
spec:
  mode: daemonset
  config: |
    receivers:
      # Accept OTLP from apps on this node
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318

      # Also scrape Prometheus metrics from pods
      prometheus:
        config:
          scrape_configs:
          - job_name: 'kubernetes-pods'
            kubernetes_sd_configs:
            - role: pod
            relabel_configs:
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
              action: keep
              regex: true
            - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
              action: replace
              target_label: __metrics_path__

    processors:
      # Add Kubernetes metadata (pod name, namespace, node) to all telemetry
      k8sattributes:
        extract:
          metadata:
          - k8s.pod.name
          - k8s.pod.uid
          - k8s.deployment.name
          - k8s.namespace.name
          - k8s.node.name
          - k8s.pod.start_time
          - k8s.container.name
          labels:
          - tag_name: app.version
            key: app.kubernetes.io/version

      # Add resource attributes
      resource:
        attributes:
        - key: k8s.cluster.name
          value: production-us-east-1
          action: upsert
        - key: deployment.environment
          value: production
          action: upsert

      # Batch for efficiency (reduce API calls to backends)
      batch:
        timeout: 1s
        send_batch_size: 1024

      # Memory limiter (prevent OOM in Collector itself)
      memory_limiter:
        limit_mib: 512
        spike_limit_mib: 128
        check_interval: 5s

    exporters:
      # Export traces to Jaeger
      otlp/jaeger:
        endpoint: jaeger-collector.tracing.svc:4317
        tls:
          insecure: true

      # Export metrics in Prometheus format (scraped by Prometheus)
      prometheus:
        endpoint: "0.0.0.0:8889"
        namespace: otel

      # Export logs to Loki
      loki:
        endpoint: http://loki.monitoring.svc:3100/loki/api/v1/push
        labels:
          resource:
            k8s.namespace.name: "namespace"
            k8s.pod.name: "pod"
            k8s.container.name: "container"

    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, k8sattributes, resource, batch]
          exporters: [otlp/jaeger]
        metrics:
          receivers: [otlp, prometheus]
          processors: [memory_limiter, k8sattributes, resource, batch]
          exporters: [prometheus]
        logs:
          receivers: [otlp]
          processors: [memory_limiter, k8sattributes, resource, batch]
          exporters: [loki]
```

---

## 🔧 Auto-Instrumentation — Zero Code Changes

The OTel Operator can automatically inject OTel SDKs into your pods using a sidecar or init container. Your developers don't change any code.

```bash
# Install OTel Operator
kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/latest/download/opentelemetry-operator.yaml
```

```yaml
# Define what auto-instrumentation looks like
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: auto-instrumentation
  namespace: production
spec:
  # Where to send the telemetry
  exporter:
    endpoint: http://otel-collector.observability.svc:4317

  propagators:
  - tracecontext
  - baggage
  - b3    # for services using B3 headers (Zipkin-compatible)

  sampler:
    type: parentbased_traceidratio
    argument: "0.1"    # sample 10% of traces (adjust for your volume)

  java:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
    env:
    - name: OTEL_INSTRUMENTATION_JDBC_ENABLED
      value: "true"
    - name: OTEL_INSTRUMENTATION_SPRING_WEB_ENABLED
      value: "true"

  python:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:latest
    env:
    - name: OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED
      value: "true"

  nodejs:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:latest

  dotnet:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-dotnet:latest
```

```yaml
# Add annotation to deployment — that's ALL the developer needs to do
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-java: "true"    # for Java
        # instrumentation.opentelemetry.io/inject-python: "true"  # for Python
        # instrumentation.opentelemetry.io/inject-nodejs: "true"  # for Node.js
```

---

## 🔧 Manual Instrumentation — When You Need Control

### Go
```go
package main

import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
    "go.opentelemetry.io/otel/metric"
    "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc"
    sdkmetric "go.opentelemetry.io/otel/sdk/metric"
)

// Setup (call once at startup)
func setupOTel(ctx context.Context) (func(context.Context) error, error) {
    // Traces
    traceExporter, _ := otlptracegrpc.New(ctx,
        otlptracegrpc.WithEndpoint("otel-collector:4317"),
        otlptracegrpc.WithInsecure(),
    )
    res, _ := resource.New(ctx,
        resource.WithAttributes(
            semconv.ServiceName("payment-service"),
            semconv.ServiceVersion("2.1.0"),
            semconv.DeploymentEnvironment("production"),
        ),
    )
    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(traceExporter),
        sdktrace.WithResource(res),
        sdktrace.WithSampler(sdktrace.TraceIDRatioBased(0.1)),  // 10% sampling
    )
    otel.SetTracerProvider(tp)

    // Metrics
    metricExporter, _ := otlpmetricgrpc.New(ctx,
        otlpmetricgrpc.WithEndpoint("otel-collector:4317"),
        otlpmetricgrpc.WithInsecure(),
    )
    mp := sdkmetric.NewMeterProvider(
        sdkmetric.WithReader(sdkmetric.NewPeriodicReader(metricExporter)),
        sdkmetric.WithResource(res),
    )
    otel.SetMeterProvider(mp)

    return func(ctx context.Context) error {
        tp.Shutdown(ctx)
        mp.Shutdown(ctx)
        return nil
    }, nil
}

// Usage in your handler
var tracer = otel.Tracer("payment-service")
var meter = otel.Meter("payment-service")

// Metrics (created once, used many times)
var paymentsCounter metric.Int64Counter
var paymentDuration metric.Float64Histogram

func init() {
    paymentsCounter, _ = meter.Int64Counter("payments.total",
        metric.WithDescription("Total payment attempts"))
    paymentDuration, _ = meter.Float64Histogram("payments.duration",
        metric.WithDescription("Payment processing time"),
        metric.WithUnit("s"))
}

func HandlePayment(w http.ResponseWriter, r *http.Request) {
    // Start a span — this shows up as a block in the trace waterfall
    ctx, span := tracer.Start(r.Context(), "handle-payment",
        trace.WithAttributes(
            attribute.String("payment.method", r.FormValue("method")),
            attribute.String("payment.currency", r.FormValue("currency")),
        ))
    defer span.End()  // span ends when function returns

    start := time.Now()

    // Nested span for database call
    ctx, dbSpan := tracer.Start(ctx, "db.save-transaction")
    err := db.SaveTransaction(ctx, payment)
    dbSpan.End()

    if err != nil {
        // Record the error on the span — shows as red in Jaeger
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
        paymentsCounter.Add(ctx, 1, metric.WithAttributes(
            attribute.String("status", "error"),
        ))
        http.Error(w, "Payment failed", 500)
        return
    }

    // Record success metrics
    duration := time.Since(start).Seconds()
    paymentDuration.Record(ctx, duration, metric.WithAttributes(
        attribute.String("payment.method", r.FormValue("method")),
    ))
    paymentsCounter.Add(ctx, 1, metric.WithAttributes(
        attribute.String("status", "success"),
    ))

    // Propagate trace context to outgoing HTTP calls
    req, _ := http.NewRequestWithContext(ctx, "POST", "https://stripe.com/v1/charges", body)
    otel.GetTextMapPropagator().Inject(ctx, propagation.HeaderCarrier(req.Header))
    // The trace-id header is injected into the request — Stripe's span will link to ours
}
```

### Python (FastAPI)
```python
from opentelemetry import trace, metrics
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.sqlalchemy import SQLAlchemyInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

# Setup
provider = TracerProvider()
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="otel-collector:4317"))
)
trace.set_tracer_provider(provider)

# Auto-instrument frameworks (zero code in handlers)
FastAPIInstrumentor.instrument_app(app)
SQLAlchemyInstrumentor().instrument()      # instruments all DB calls
HTTPXClientInstrumentor().instrument()     # instruments all outgoing HTTP

# Manual trace in business logic
tracer = trace.get_tracer(__name__)

@app.post("/payments")
async def process_payment(payment: PaymentRequest):
    with tracer.start_as_current_span("process-payment") as span:
        span.set_attribute("payment.amount", payment.amount)
        span.set_attribute("payment.currency", payment.currency)

        # Any nested function calls are automatically part of this trace
        result = await charge_card(payment)

        span.set_attribute("payment.transaction_id", result.transaction_id)
        return result
```

---

## 💡 OTel vs Direct SDK (Datadog, New Relic)

| | OpenTelemetry | Vendor SDK (Datadog, etc.) |
|---|---|---|
| **Vendor lock-in** | ❌ None — switch backends anytime | ✅ Locked to vendor |
| **Code changes to switch** | None (reconfigure Collector) | Re-instrument everything |
| **Community** | Massive (CNCF, vendor-backed) | Vendor-only |
| **Auto-instrumentation** | ✅ Most frameworks | ✅ Most frameworks |
| **Maturity** | Traces: stable, Metrics: stable, Logs: GA | Mature |
| **Best for** | Any new project, avoiding lock-in | If you're all-in on one vendor |

---

## 📊 Connecting the Three Signals (Why OTel Shines)

The real power: a log line has a trace-id, and the trace has a span that links to the exact log. Click from Grafana alert → Loki log → Jaeger trace → exact database call that was slow. All connected.

```go
// OTel automatically injects trace context into logs
import (
    "go.opentelemetry.io/otel/trace"
    "go.uber.org/zap"
)

func processOrder(ctx context.Context, orderID string) error {
    span := trace.SpanFromContext(ctx)
    traceID := span.SpanContext().TraceID().String()
    spanID  := span.SpanContext().SpanID().String()

    // Log with trace context — Loki/Grafana can now link log to trace
    logger.Info("Processing order",
        zap.String("order_id", orderID),
        zap.String("trace_id", traceID),  // ← this links log to trace
        zap.String("span_id",  spanID),
    )
}
```
