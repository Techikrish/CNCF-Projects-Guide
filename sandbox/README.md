# 🟠 CNCF Sandbox Projects (143 Projects)

> Sandbox projects are early-stage. They're worth watching and evaluating, but not necessarily production-ready yet. Review each project's maturity before adopting.

---

## Why Sandbox Matters

Sandbox projects are where innovation happens. Cilium was once sandbox. Argo was sandbox. Some of today's sandbox projects will be the graduated projects everyone relies on in 3 years.

**Before adopting a sandbox project:**
- Check the GitHub activity (commits, issues, PR response time)
- Check production adoption (who else is using it in prod?)
- Check security posture (any security audits?)
- Have a migration plan if the project stalls

---

## Notable Sandbox Projects (Production-Worthy)

| Project | Category | What It Does | Why Notable |
|---|---|---|---|
| **External Secrets Operator** | Security | Sync secrets from Vault/AWS/GCP to K8s | Widely adopted, becoming de-facto standard |
| **Velero** | DR | Kubernetes backup and disaster recovery | Standard for K8s backup |
| **Cluster API** | Infrastructure | Declarative cluster lifecycle management | Used by many managed K8s offerings |
| **KubeArmor** | Security | eBPF-based syscall enforcement | Runtime security hardening |
| **Inspektor Gadget** | Observability | eBPF-based debugginging tools | Powerful debugging for K8s |
| **K8sGPT** | AI/Ops | AI-powered K8s diagnostics | Emerging, worth watching |
| **ORAS** | Registry | Store any artifact in OCI registry | Used by Helm 3, Cosign |
| **OpenEBS** | Storage | Container-native storage | Mature, widely used |
| **MetalLB** | Networking | LoadBalancer for bare metal K8s | Essential for on-prem |
| **Dex** | Security | OIDC connector hub | Federation for multiple IdPs |

---

## Full Sandbox Project List

### AI/ML/Data
| Project | What It Does |
|---|---|
| HAMi | Heterogeneous AI computing multiplexing |
| KAITO | Kubernetes AI Toolchain Operator — GPU-aware model deployment |
| ModelPack | ML model packaging and serving |

### Application Platform
| Project | What It Does |
|---|---|
| Capsule | Multi-tenancy framework for K8s |
| Clusterpedia | Unified multi-cluster resource search |
| DevSpace | Fast developer inner loop for K8s |
| Devfile | Open standard for developer workspace configuration |
| KCL | Constraint-based configuration and policy language |
| KitOps | ML model packaging using OCI standards |
| Konveyor | Application migration and modernization |
| KusionStack | Intent-driven platform engineering |
| OpenChoreo | Internal developer platform |
| Cozystack | Kubernetes distribution for private clouds |

### Chaos Engineering
| Project | What It Does |
|---|---|
| ChaosBlade | Multi-platform chaos engineering tool from Alibaba |

### CI/CD & Build
| Project | What It Does |
|---|---|
| Cartography | Graph-based infrastructure security mapping |
| Copa | Patch container images without rebuilding them |
| Dalec | Build containers with package managers |

### Cluster Lifecycle
| Project | What It Does |
|---|---|
| Cluster API | Declarative API for K8s cluster lifecycle |
| ClusterNet | Multi-cluster networking and orchestration |
| Kubean | Cluster lifecycle management via Kubespray |
| Kubeclipper | Lightweight K8s cluster management |

### Data Management
| Project | What It Does |
|---|---|
| CloudNativePG | PostgreSQL operator for Kubernetes |
| Drasi | Real-time query infrastructure for event-driven apps |
| K8up | Backup operator using Restic |
| Kanister | Data management workflows for K8s applications |

### DNS & Service Discovery
| Project | What It Does |
|---|---|
| BFE | Open Platform for Front-End |

### Edge & IoT
| Project | What It Does |
|---|---|
| Akri | Kubernetes resource interface for edge devices |
| Kairos | Immutable Linux distribution for edge K8s |
| Kuasar | Multi-sandbox container runtime |

### Identity & Security
| Project | What It Does |
|---|---|
| Athenz | Fine-grained role-based authorization |
| Bank-Vaults | Secrets operator built on HashiCorp Vault |
| Confidential Containers | TEE-based confidential computing for K8s |
| ContainerSSH | SSH-to-container gateway with policy |
| Dex | OIDC identity hub / federation |
| Eraser | Remove vulnerable images from cluster |
| Hexa | Headless authorization platform |
| HolmesGPT | AI-powered security investigation |
| Inclavare Containers | Confidential computing runtime |
| KubeArmor | eBPF-based runtime security enforcement |
| Kuadrant | Multi-cluster rate limiting and auth policy |
| Keylime | Remote attestation (hardware-based) |
| OAuth2 Proxy | OAuth2 authentication proxy |

### Networking
| Project | What It Does |
|---|---|
| Antrea | CNI using Open vSwitch |
| Connect RPC | HTTP-compatible gRPC alternative |
| Kube-OVN | Kubernetes network solution based on OVN |
| KubeFleet | Multi-cluster fleet management for networking |
| KubeSlice | Network virtualization for multi-cluster |
| KubeStellar | Multi-cluster workload deployment |
| Loxilb | eBPF-based cloud-native load balancer |
| MetalLB | LoadBalancer service support for bare metal |
| NSM | Network Service Mesh — advanced L4/L7 networking |
| OVN-Kubernetes | OVN-based networking for Kubernetes |
| Submariner | Direct L3 networking across K8s clusters |

### Observability
| Project | What It Does |
|---|---|
| Headlamp | Web UI for Kubernetes |
| Inspektor Gadget | eBPF-based tracing and debugging tools |
| K8sGPT | AI-powered K8s diagnostics in natural language |
| Kepler | Kubernetes Efficient Power Level Exporter |
| Kuberhealthy | Synthetic monitoring for K8s |
| Logging Operator | Kubernetes logging subsystem operator |
| Meshery | Service mesh management plane |

### Registry & Artifacts
| Project | What It Does |
|---|---|
| Distribution | OCI-compliant registry (powers Docker Hub backend) |
| ORAS | OCI Registry As Storage — general artifact storage |
| OPCR | Open Packaging Convention Registry |

### Scheduling & Resources
| Project | What It Does |
|---|---|
| Armada | Multi-cluster batch job scheduling |
| Cadence | Distributed, scalable, durable workflow engine |
| Cluster Proportional Autoscaler | Scale deployments based on cluster size |
| CoHDI | Container Host Device Interface |
| Koordinator | Co-location and QoS scheduling |
| KUDO | Kubernetes Universal Declarative Operator |
| Kuma | Universal service mesh (Envoy-based) |

### Storage
| Project | What It Does |
|---|---|
| Carina | Local storage provisioner for K8s |
| HwameiStor | Local storage for cloud-native applications |
| OpenEBS | Container-attached storage (CAS) |
| Open Cluster Management | Multicluster management for K8s |

### Workflows & Automation
| Project | What It Does |
|---|---|
| Atlantis | Terraform pull request automation |
| Carvel | Composable tools for app deployment (ytt, kapp, etc.) |
| Clusternet | Multi-cluster management and networking |
| External Secrets Operator | Sync external secrets into K8s |
| Kured | Kubernetes node reboot daemon (for OS updates) |
| Open Cluster Management | Multi-cluster governance |
| Velero | Backup and disaster recovery for K8s |

---

## [See Individual Deep-Dives]

- [External Secrets Operator](external-secrets.md) — Essential tool, production-ready
- [KubeArmor](kubearmor.md) — Runtime enforcement
- More coming soon
