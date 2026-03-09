# 🗺️ Tool Selection Matrix

> "I need X" → use this table to find the right tool

---

## Container Orchestration
| Need | Tool | Notes |
|---|---|---|
| Run containers in production | **Kubernetes** | The default answer |
| Kubernetes on edge/IoT | **K3s + KubeEdge** | Lightweight |
| Managed K8s | EKS/GKE/AKE | Cloud provider |

## Container Runtime
| Need | Tool | Notes |
|---|---|---|
| Standard container runtime | **containerd** | Default in modern K8s |
| Security-focused (isolated) | **gVisor** or **Kata Containers** | Stronger isolation |

## Networking (CNI)
| Need | Tool | Notes |
|---|---|---|
| Simple overlay networking | **Flannel** | Dev only |
| Network policy + performance | **Cilium** | Best choice for production |
| BGP routing to bare metal | **Calico** | Good for BGP |
| Service mesh built into CNI | **Cilium** | No sidecars needed |

## Ingress / API Gateway
| Need | Tool | Notes |
|---|---|---|
| Simple HTTP routing | **nginx-ingress** or **Traefik** | Fast to set up |
| API Gateway features (auth, rate limiting) | **Emissary** or **Kong** | More features |
| Envoy-based Ingress | **Contour** | Simple, reliable |
| Part of service mesh | **Istio Gateway** | If you're already on Istio |

## Service Mesh
| Need | Tool | Notes |
|---|---|---|
| mTLS + observability, simple | **Linkerd** | Lowest overhead |
| mTLS + advanced traffic | **Istio** | Most features |
| No sidecars (eBPF-based) | **Cilium** | Requires Cilium as CNI |

## Metrics
| Need | Tool | Notes |
|---|---|---|
| Metrics collection + alerting | **Prometheus** | Standard answer |
| Long retention (> 30 days) | **Prometheus + Thanos** | S3 storage |
| Multi-tenant metrics | **Cortex** or **Thanos** | |
| High cardinality metrics | **VictoriaMetrics** | Better at high cardinality |

## Tracing
| Need | Tool | Notes |
|---|---|---|
| Distributed traces | **Jaeger** | Full-featured, K8s operator |
| Grafana-native traces | **Grafana Tempo** | Cheapest (S3), Grafana UI |
| Instrumentation standard | **OpenTelemetry** | Always use this for instrumentation |

## Logging
| Need | Tool | Notes |
|---|---|---|
| Collect logs from K8s nodes | **Fluent Bit** | Low memory |
| Complex log routing/transform | **Fluentd** | Rich plugin ecosystem |
| Log aggregation + search | **Elasticsearch + Kibana (EFK)** | Heavy but powerful |
| Log aggregation (cost-efficient) | **Loki + Grafana** | Cheaper, Grafana-native |

## Policy Enforcement
| Need | Tool | Notes |
|---|---|---|
| K8s admission policies (YAML) | **Kyverno** | Easiest to learn |
| K8s admission policies (Rego) | **OPA/Gatekeeper** | Most powerful |
| Multi-system policies (K8s + Terraform) | **OPA** | Language-agnostic |

## Security
| Need | Tool | Notes |
|---|---|---|
| TLS certificates | **cert-manager** | Non-negotiable |
| Runtime threat detection | **Falco** | Detect attacks as they happen |
| Workload identity | **SPIFFE/SPIRE** | Cryptographic identity |
| Syscall enforcement | **KubeArmor** | Block malicious syscalls |
| Image scanning | **Harbor + Trivy** | Built-in to Harbor |
| Image signing | **Cosign + Kyverno** | Sign and verify |

## Secrets Management
| Need | Tool | Notes |
|---|---|---|
| Sync secrets from Vault/AWS | **External Secrets Operator** | Best practice |
| Secret store (self-hosted) | **HashiCorp Vault** | Full secret lifecycle |
| Inject secrets as env/files | **Vault Agent** or **ESO** | |

## Identity / Auth
| Need | Tool | Notes |
|---|---|---|
| SSO / OIDC provider | **Keycloak** | Full IAM platform |
| Add auth to any app | **OAuth2 Proxy** | Sidecar approach |
| Fine-grained authorization | **OpenFGA** | Google Zanzibar model |

## Storage
| Need | Tool | Notes |
|---|---|---|
| Block storage on bare metal | **Longhorn** (simple) or **Rook/Ceph** (powerful) | |
| Object storage (S3-compatible) | **MinIO** or **Rook Object Store** | |
| Distributed SQL | **TiKV + TiDB** | |
| MySQL horizontal scaling | **Vitess** | Used by YouTube, Slack |

## GitOps
| Need | Tool | Notes |
|---|---|---|
| GitOps with UI | **Argo CD** | Best UI, widely adopted |
| GitOps API-first | **Flux** | Simpler, composable |
| Helm-only GitOps | **Helmfile** | Simple, not a full GitOps tool |

## CI/CD
| Need | Tool | Notes |
|---|---|---|
| Kubernetes-native pipelines | **Argo Workflows** | DAG-based |
| Helm package management | **Helm** | Standard |
| Canary / Blue-Green | **Argo Rollouts** | Best for progressive delivery |
| Build images (no Docker) | **Buildpacks** or **Kaniko** | |

## Autoscaling
| Need | Tool | Notes |
|---|---|---|
| CPU/memory-based scaling | **HPA** (built-in K8s) | |
| Queue/event-based scaling | **KEDA** | Essential for event-driven |
| Scale-to-zero HTTP | **Knative** | |
| Node autoscaling | **Cluster Autoscaler** or **Karpenter** | Karpenter for AWS |

## Cost Management
| Need | Tool | Notes |
|---|---|---|
| Cost per namespace/deployment | **OpenCost** | Open source |
| Detailed FinOps | **Kubecost** | Commercial (OpenCost-based) |

## Chaos Engineering
| Need | Tool | Notes |
|---|---|---|
| K8s chaos experiments | **Chaos Mesh** | Rich UI, many fault types |
| GitOps-native chaos | **LitmusChaos** | ChaosHub integration |

## ML / AI
| Need | Tool | Notes |
|---|---|---|
| ML pipelines on K8s | **Kubeflow** | Full ML platform |
| Model serving | **KServe** | Multi-framework serving |
| Scale on GPU workloads | **Volcano** | Batch scheduling |
| AI node auto-provisioning | **KAITO** | GPU-aware scheduling |

## Edge
| Need | Tool | Notes |
|---|---|---|
| K8s on edge devices | **KubeEdge** | Cloud-edge sync |
| Lightweight K8s | **K3s** | Sub-node footprint |

## Messaging
| Need | Tool | Notes |
|---|---|---|
| Kafka on Kubernetes | **Strimzi** | Kafka operator |
| Lightweight messaging | **NATS** | JetStream for persistence |
| Event bus for K8s | **Argo Events** | K8s-native event router |
