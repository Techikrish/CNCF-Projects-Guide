# ⬛ CNCF Archived Projects

> These projects have been archived — they are no longer maintained or have been superseded. If you're using them, you should migrate.

---

| Project | Status | Migration Path |
|---|---|---|
| **rkt** (container runtime) | Archived 2019 | Migrate to **containerd** |
| **OpenTracing** | Merged into OTel 2021 | Migrate to **OpenTelemetry** |
| **OpenCensus** | Merged into OTel 2021 | Migrate to **OpenTelemetry** |
| **Brigade** | Archived 2022 | Use **Argo Workflows** or **Tekton** |
| **Open Service Mesh (OSM)** | Archived 2023 | Migrate to **Istio**, **Linkerd**, or **Cilium** |
| **Keptn** | Archived 2024 | Use **Argo Rollouts** for progressive delivery |
| **Krustlet** | Archived 2022 | Use **wasmCloud** for WebAssembly |
| **OpenMetrics** | Merged into **Prometheus** | Use Prometheus exposition format |
| **PARSEC** | Archived 2023 | Use platform-native HSM integrations |
| **Piraeus** | Archived 2024 | Use **Longhorn** or **Rook** |
| **Teller** | Archived | Use **External Secrets Operator** |
| **Kuma** (moved from sandbox) | Check status | Evaluate vs Istio/Linkerd |

---

## Migration Notes

### OpenTracing → OpenTelemetry

OpenTracing was a tracing-only API. OpenTelemetry replaces it with support for traces, metrics, and logs with a more complete API.

```go
// OLD (OpenTracing — do not use):
import "github.com/opentracing/opentracing-go"
span := opentracing.StartSpan("operation")

// NEW (OpenTelemetry):
import "go.opentelemetry.io/otel"
tracer := otel.Tracer("service-name")
ctx, span := tracer.Start(ctx, "operation")
```

### rkt → containerd

rkt had a different container model (systemd-based). containerd is the standard CRI-compliant runtime now supported by all Kubernetes distributions.

```bash
# If you have rkt-based tooling, replace with crictl:
rkt list → crictl ps
rkt image list → crictl images
rkt enter <pod> → crictl exec -it <container-id> bash
```

### Open Service Mesh → Istio or Linkerd

OSM used the SMI (Service Mesh Interface) spec. Migration to Istio or Linkerd requires re-configuring traffic policies, but the concepts map:

| OSM | Istio Equivalent | Linkerd Equivalent |
|---|---|---|
| SMI TrafficPolicy | VirtualService + DestinationRule | ServiceProfile |
| SMI TrafficTarget | AuthorizationPolicy | Server + ServerAuthorization |
| TrafficSpec | VirtualService.http[].match | ServiceProfile routes |
