# 📦 containerd

> **Maturity:** 🟢 Graduated | **Category:** Container Runtime
> **Language:** Go | **License:** Apache 2.0 | **Created by:** Docker (donated 2017)

---

## 🧠 What Is containerd and Why Does It Matter?

When kubelet on a Kubernetes node needs to run a container, it doesn't do it directly. It talks to a **container runtime** via the CRI (Container Runtime Interface). containerd is the container runtime that actually:

1. Pulls the container image from a registry
2. Unpacks the image layers
3. Sets up the container filesystem (overlayfs)
4. Starts the container process with the right namespaces and cgroups
5. Manages the container's lifecycle (start/stop/delete)

containerd was originally part of Docker. Docker donated it to CNCF as a standalone daemon. When Kubernetes deprecated dockershim (the Docker-to-Kubernetes adapter), most clusters migrated to containerd directly — it's now the default runtime in EKS, GKE, and AKS.

**As an SRE, you'll interact with containerd when:**
- Debugging why a container isn't starting
- Pre-pulling images on nodes before deployments
- Managing image garbage collection
- Investigating disk usage on nodes

---

## 🔧 crictl — The Tool for Inspecting containerd

`crictl` is the command-line tool for container runtimes (like `docker` but directly to containerd, bypassing Kubernetes):

```bash
# Install crictl (usually pre-installed on K8s nodes)
VERSION="v1.28.0"
curl -L https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz | tar -xz
sudo mv crictl /usr/local/bin/

# Configure to talk to containerd
cat > /etc/crictl.yaml << EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

```bash
# ─── PODS AND CONTAINERS ───────────────────────────────
crictl pods                           # list all pods
crictl pods --name payment-service    # filter by pod name
crictl ps                             # list running containers
crictl ps -a                          # list all containers (including stopped)

# Get container ID for a specific pod
PODID=$(crictl pods --name payment-service -q)
crictl ps --pod $PODID

# Inspect a container
crictl inspect <container-id>

# Get container logs (crictl, not kubectl)
crictl logs <container-id>
crictl logs -f <container-id>         # follow
crictl logs --tail=100 <container-id> # last 100 lines

# Execute command in container
crictl exec -it <container-id> bash

# ─── IMAGES ────────────────────────────────────────────
crictl images                         # list all images on node
crictl images | grep payment-service  # filter
crictl pull registry.company.com/payment-service:v2.1.0  # pre-pull image
crictl rmi <image-id>                 # remove image

# ─── DEBUGGING ─────────────────────────────────────────
# Check container stats (CPU, memory)
crictl stats
crictl stats <container-id>

# Inspect pod sandbox (network namespace)
crictl inspectp <pod-id>
```

---

## 🔧 containerd Image Management

```bash
# containerd stores images in namespaces — Kubernetes uses the "k8s.io" namespace
ctr -n k8s.io images ls              # list all images (kubernetes namespace)
ctr -n k8s.io images pull docker.io/library/nginx:latest  # pull image
ctr -n k8s.io images rm docker.io/library/nginx:latest    # remove image

# Check disk usage by images
ctr -n k8s.io images ls | awk '{print $NF}' | tail -n +2 | sort -rh | head -20
```

---

## 🔧 Garbage Collection (Managing Disk)

Nodes can fill up with old images. containerd has GC built-in, but you can trigger it:

```bash
# Check disk usage on the node
df -h /var/lib/containerd

# containerd GC configuration (in /etc/containerd/config.toml)
[plugins."io.containerd.gc.v1.scheduler"]
  pause_threshold = 0.02
  deletion_threshold = 0
  mutation_threshold = 100
  schedule_delay = "0s"
  startup_delay = "100ms"

# Kubelet also manages image GC:
# imageGCHighThresholdPercent: 85  # start GC when disk > 85%
# imageGCLowThresholdPercent: 80   # GC until disk < 80%
```

---

## 🔧 containerd Configuration

```toml
# /etc/containerd/config.toml

version = 2

[grpc]
  address = "/run/containerd/containerd.sock"

[plugins."io.containerd.grpc.v1.cri"]
  # Configure sandbox image (pause container)
  sandbox_image = "registry.k8s.io/pause:3.9"

  [plugins."io.containerd.grpc.v1.cri".containerd]
    snapshotter = "overlayfs"          # filesystem driver

    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        SystemdCgroup = true           # use systemd cgroup manager

  # Private registry configuration
  [plugins."io.containerd.grpc.v1.cri".registry]
    [plugins."io.containerd.grpc.v1.cri".registry.mirrors]
      [plugins."io.containerd.grpc.v1.cri".registry.mirrors."registry.company.com"]
        endpoint = ["https://registry.company.com"]
    [plugins."io.containerd.grpc.v1.cri".registry.configs]
      [plugins."io.containerd.grpc.v1.cri".registry.configs."registry.company.com".auth]
        username = "_json_key"
        password = '{"type": "service_account", ...}'    # or use TLS
```

---

## 📊 SRE: Node Image Pre-Pulling

For zero-downtime deployments, pre-pull images on nodes before deployment:

```yaml
# DaemonSet to pre-pull image on all nodes
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: image-puller
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: image-puller
  template:
    spec:
      initContainers:
      - name: pull-payment-service
        image: registry.company.com/payment-service:v2.2.0
        command: ["true"]    # just pulling the image, not running anything
      containers:
      - name: pause
        image: registry.k8s.io/pause:3.9
```

After the DaemonSet is Running (all nodes have pulled the image), delete it and do your deployment — rollout will be instant since images are cached.
