# CNCF Projects — Deep Reference Guide for DevOps & SRE Engineers

---

## 💡 Why I Created This Repo

A while back I visited the [CNCF (Cloud Native Computing Foundation) website](https://www.cncf.io/projects/) to explore what tools are available for Kubernetes and cloud-native infrastructure. What I found was overwhelming — **over 200 projects** across Graduated, Incubating, Sandbox, and Archived tiers. Each one had a homepage, a GitHub repo, its own documentation site, its own getting-started guide.

The problem? **There was no single place that explained, in plain language, what each project actually does, why it exists, when to use it, and how to get started.** To understand even one project properly, you had to jump between the CNCF landing page, the project's own docs site, GitHub READMEs, and blog posts — and still come away unsure whether it was the right tool for your use case.

As a DevOps/SRE engineer I kept running into questions like:

- *"I need to manage TLS certificates — is cert-manager the right choice? How does it compare to doing it manually?"*
- *"My team wants distributed tracing — should I use Jaeger or OpenTelemetry or both? What's the difference?"*
- *"KEDA vs HPA — when does KEDA actually matter?"*
- *"Someone mentioned Kyverno and OPA both do policies — which one should I pick?"*

Answering each of these required hours of research across multiple sites.

**So I built this repo.** The goal is simple: a DevOps or SRE engineer should be able to open any file in this repo, read it once, and walk away knowing:
- What the project is and why it was created
- How it works internally (not just what to `helm install`)
- When to use it and when NOT to use it
- How it compares to alternatives
- Real production YAML, commands, and runbooks — not toy examples

You shouldn't need to visit CNCF, the project website, or any other documentation to understand the tools here. **This repo is the one-stop reference.**

> Every project documented here is written for engineers who need to **understand, deploy, and operate** these tools. No hand-waving. Real YAML, real commands, real runbooks.

---

## 🗺️ Not Sure Where to Start?

If you're new to cloud-native tooling, don't try to read everything. Here's a suggested path:

1. **Read the [DevOps Starter Stack](guides/devops-starter-stack.md) guide first** — it tells you what to install and in what order for a production cluster
2. **Then read the [Tool Selection Matrix](guides/tool-selection-matrix.md)** — when you have a specific need, this tells you which project to reach for
3. **Deep-dive individual projects** when you're evaluating or operating one

---

## 🎯 How to Use This Guide

**New to CNCF?** Start with the [DevOps Starter Stack guide](guides/devops-starter-stack.md) — it tells you what to install first and why.

**Debugging an issue?** Jump straight to the relevant project's runbook section.

**Evaluating a tool?** Every document has a comparison table showing when to pick that tool vs alternatives.

---

## 🟢 Graduated Projects (Production-Ready)

Projects that have demonstrated production adoption, governance, and security practices.

### Orchestration
| Project | What It Does |
|---|---|
| [Kubernetes](graduated/orchestration/kubernetes.md) | Container orchestration — the foundation of everything |

### Container Runtime
| Project | What It Does |
|---|---|
| [containerd](graduated/runtime/containerd.md) | Low-level container runtime (what actually runs containers on each node) |

### Networking
| Project | What It Does |
|---|---|
| [Cilium](graduated/networking/cilium.md) | eBPF-powered CNI, network policy, observability, service mesh without sidecars |
| [CoreDNS](graduated/networking/coredns.md) | Kubernetes DNS — service discovery via DNS |
| [Istio](graduated/networking/istio.md) | Full-featured service mesh with Envoy proxy |
| [Linkerd](graduated/networking/linkerd.md) | Lightweight service mesh with Rust proxy |

### Observability
| Project | What It Does |
|---|---|
| [Prometheus](graduated/observability/prometheus.md) | Metrics collection, alerting, PromQL |
| [Fluentd](graduated/observability/fluentd.md) | Log collection and routing |
| [Jaeger](graduated/observability/jaeger.md) | Distributed tracing |

### Security
| Project | What It Does |
|---|---|
| [cert-manager](graduated/security/cert-manager.md) | Automatic TLS certificate lifecycle management |
| [Falco](graduated/security/falco.md) | Runtime security — detect threats via syscall monitoring |
| [OPA/Gatekeeper](graduated/security/opa.md) | Policy engine — enforce rules via admission webhook |
| [SPIFFE/SPIRE](graduated/security/spiffe-spire.md) | Workload identity — cryptographic identity for any service |
| [in-toto](graduated/security/in-toto.md) | Supply chain security — verify every step of your build pipeline |
| [TUF](graduated/security/tuf.md) | Secure software update framework |

### Storage
| Project | What It Does |
|---|---|
| [etcd](graduated/storage/etcd.md) | Distributed key-value store — Kubernetes' database |
| [Rook](graduated/storage/rook.md) | Kubernetes operator for Ceph storage |
| [TiKV](graduated/storage/tikv.md) | Distributed transactional key-value store |
| [Vitess](graduated/storage/vitess.md) | Horizontal MySQL sharding |
| [CubeFS](graduated/storage/cubefs.md) | Cloud-native distributed file system |

### CI/CD
| Project | What It Does |
|---|---|
| [Argo](graduated/cicd/argo.md) | GitOps (Argo CD), Workflows, Rollouts (canary/blue-green), Events |
| [Flux](graduated/cicd/flux.md) | GitOps — Git as source of truth for cluster state |
| [Helm](graduated/cicd/helm.md) | Package manager for Kubernetes |

### Registry
| Project | What It Does |
|---|---|
| [Harbor](graduated/registry/harbor.md) | Private container registry with scanning and RBAC |

### Messaging
| Project | What It Does |
|---|---|
| [CloudEvents](graduated/messaging/cloudevents.md) | Standard event format for event-driven systems |
| [Dragonfly](graduated/messaging/dragonfly.md) | P2P image distribution — speeds up image pulls at scale |

### Serverless & Scaling
| Project | What It Does |
|---|---|
| [KEDA](graduated/serverless/keda.md) | Scale pods based on Kafka/SQS/Redis/any external metric |
| [Knative](graduated/serverless/knative.md) | Serverless on Kubernetes — scale to zero HTTP workloads |

### Developer Tools
| Project | What It Does |
|---|---|
| [Crossplane](graduated/developer/crossplane.md) | Infrastructure as code via Kubernetes CRDs |
| [Dapr](graduated/developer/dapr.md) | Distributed application runtime — portable building blocks |
| [KubeEdge](graduated/developer/kubeedge.md) | Extend Kubernetes to edge devices |

---

## 🟡 Incubating Projects (Production-Ready, Growing)

### Observability
| Project | What It Does |
|---|---|
| [OpenTelemetry](incubating/observability/opentelemetry.md) | Unified observability framework — traces, metrics, logs |
| [Thanos](incubating/observability/thanos.md) | Long-term Prometheus storage and multi-cluster querying |
| [OpenCost](incubating/observability/opencost.md) | Kubernetes cost visibility — cost per namespace/deployment/team |
| [Cortex](incubating/observability/cortex.md) | Multi-tenant Prometheus |

### Security
| Project | What It Does |
|---|---|
| [Kyverno](incubating/security/kyverno.md) | K8s-native policy engine using YAML (easier than OPA) |
| [Keycloak](incubating/security/keycloak.md) | Identity provider — SSO, OAuth2, OIDC, LDAP |
| [Cloud Custodian](incubating/security/cloud-custodian.md) | Cloud resource compliance automation |
| [Kubescape](incubating/security/kubescape.md) | Kubernetes security posture scanning |
| [OpenFGA](incubating/security/openfga.md) | Fine-grained authorization (Google Zanzibar model) |

### Networking
| Project | What It Does |
|---|---|
| [gRPC](incubating/networking/grpc.md) | High-performance RPC framework |
| [Contour](incubating/networking/contour.md) | Kubernetes Ingress controller (Envoy-based) |
| [Emissary-Ingress](incubating/networking/emissary-ingress.md) | Kubernetes API Gateway (Envoy-based) |
| [CNI](incubating/networking/cni.md) | Container Network Interface specification |

### Messaging
| Project | What It Does |
|---|---|
| [NATS](incubating/messaging/nats.md) | Cloud-native messaging system |
| [Strimzi](incubating/messaging/strimzi.md) | Apache Kafka operator for Kubernetes |

### Storage
| Project | What It Does |
|---|---|
| [Longhorn](incubating/storage/longhorn.md) | Simple distributed block storage for bare metal |
| [Fluid](incubating/storage/fluid.md) | Dataset orchestration for ML workloads |

### Developer Tools
| Project | What It Does |
|---|---|
| [Backstage](incubating/developer/backstage.md) | Internal developer platform — service catalog, golden paths |
| [KubeFlow](incubating/developer/kubeflow.md) | ML platform on Kubernetes |
| [OpenFeature](incubating/developer/openfeature.md) | Feature flagging standard |
| [Volcano](incubating/developer/volcano.md) | Batch scheduling for HPC/ML on Kubernetes |
| [KubeVela](incubating/developer/kubevela.md) | Application delivery platform (OAM standard) |

### CI/CD & Operators
| Project | What It Does |
|---|---|
| [Operator Framework](incubating/cicd/operator-framework.md) | SDK for building Kubernetes operators |
| [OpenKruise](incubating/cicd/openkruise.md) | Advanced workload management beyond built-in K8s |
| [Buildpacks](incubating/cicd/buildpacks.md) | Turn app source code into container images without Dockerfiles |

### Chaos Engineering
| Project | What It Does |
|---|---|
| [Chaos Mesh](incubating/chaos/chaos-mesh.md) | Cloud-native chaos engineering platform |
| [LitmusChaos](incubating/chaos/litmuschaos.md) | Chaos engineering with GitOps and Litmus Portal |

### Registry
| Project | What It Does |
|---|---|
| [Artifact Hub](incubating/registry/artifact-hub.md) | Find and publish Helm charts, OPA policies, K8s operators |
| [Notary](incubating/registry/notary.md) | Content trust and image signing (TUF-based) |

---

## 🟠 Sandbox Projects (Early Stage, Worth Watching)

See [sandbox/README.md](sandbox/README.md) for the full list of 143 projects.

**Notable sandbox projects:**
| Project | What It Does |
|---|---|
| [External Secrets Operator](sandbox/external-secrets.md) | Sync secrets from Vault/AWS/GCP to Kubernetes Secrets |
| [KubeArmor](sandbox/kubearmor.md) | Kernel-level security enforcement (block syscalls) |
| [Inspektor Gadget](sandbox/inspektor-gadget.md) | eBPF-based debugging tools for K8s |
| [K8sGPT](sandbox/k8sgpt.md) | AI-powered Kubernetes diagnostics |
| [ORAS](sandbox/oras.md) | OCI Registry As Storage — store any artifact in container registry |
| [OpenEBS](sandbox/openebs.md) | Container-native storage from MayaData |
| [Cluster API](sandbox/cluster-api.md) | Declarative API for cluster lifecycle management |
| [Velero](sandbox/velero.md) | Kubernetes backup and disaster recovery |

---

## 📚 Guides

| Guide | Description |
|---|---|
| [DevOps Starter Stack](guides/devops-starter-stack.md) | What to install first — the essential production stack |
| [SRE Observability Stack](guides/sre-observability-stack.md) | The full OTel → Prometheus → Jaeger → Grafana stack |
| [Service Mesh Comparison](guides/service-mesh-comparison.md) | Cilium vs Istio vs Linkerd — when to use which |
| [Tool Selection Matrix](guides/tool-selection-matrix.md) | "I need X" → "Use Y" for every common need |

---

## 📖 Legend

| Badge | Meaning |
|---|---|
| 🟢 Graduated | Production-proven, stable API, active security process |
| 🟡 Incubating | Production-ready, growing adoption, healthy project |
| 🟠 Sandbox | Early stage, experimental, evaluate before adopting |
| ⬛ Archived | Superseded by another project, use the migration path |
