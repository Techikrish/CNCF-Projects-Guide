# 🦅 Falco

> **Maturity:** 🟢 Graduated | **Category:** Runtime Security & Threat Detection
> **Language:** C++ | **License:** Apache 2.0 | **Created by:** Sysdig (2016)

---

## 🧠 What Is Falco and Why Does It Exist?

Container security tools typically scan images *before* they run — checking for known CVEs in packages. But what happens at runtime? What if a container's legitimate application gets exploited? What if a process opens a shell inside a "read-only" container? What if malware starts reading `/etc/passwd`?

**Falco detects these threats as they happen.** It monitors every system call (syscall) made by every process on every node in your cluster. It compares those syscalls against a rule set, and when something suspicious happens — a container spawning a shell, reading sensitive files, making unexpected network connections — Falco fires an alert in milliseconds.

Think of it as **EDR (Endpoint Detection and Response) for Kubernetes** — but open source, built for containers, and with rules you define.

---

## 🏗️ How Falco Works Technically

```
Process in container makes a system call
  (e.g., exec("/bin/bash"), open("/etc/shadow"), connect("1.2.3.4:4444"))
         │
         ▼
Linux Kernel system call hook
  ├── Falco eBPF probe (modern, recommended) — attached to syscall tracepoints
  │   OR
  └── Falco kernel module (older, requires kernel headers)
         │
         ▼
Falco Engine
  ├── Parses syscall arguments (who made it, from which container, what args)
  ├── Enriches with Kubernetes metadata (pod name, namespace, labels, image)
  └── Evaluates against rules
         │
         ▼
Rule matches? → Alert (JSON event)
         │
         ▼
Falcosidekick → Slack, PagerDuty, Elasticsearch, Loki, etc.
```

**Why eBPF?** The eBPF probe is loaded into the kernel without requiring kernel module compilation. It works across kernel versions and doesn't require recompilation. On modern kernels, it's preferred over the kernel module.

---

## 📋 Default Rules — What Falco Detects Out of the Box

Falco ships with 60+ default rules. These cover the most common attack patterns:

| Rule | What Triggers It | Severity |
|---|---|---|
| `Terminal shell in container` | `bash`, `sh`, `zsh` spawned inside a running container | WARNING |
| `Write below binary dir` | Writing to `/bin`, `/usr/bin`, `/sbin` | ERROR |
| `Read sensitive file untrusted` | Process reads `/etc/shadow`, `/etc/sudoers`, SSH keys | WARNING |
| `Detect outbound connections to common miner pool ports` | Connection to known crypto miner ports | CRITICAL |
| `Modify binary dirs` | Changing files in binary directories | ERROR |
| `Create files below dev` | Writing to `/dev` (exfiltration technique) | ERROR |
| `Run shell untrusted` | Unexpected shell spawn from a web server process | WARNING |
| `DB program spawned process` | Database spawning a child process (potential RCE) | NOTICE |
| `Unexpected K8s nodeport connection` | Process connects to K8s NodePort API | WARNING |
| `Contact K8s API Server From Container` | Direct API server calls from a container | NOTICE |
| `Excessively Privileged Container` | Container started with full root capabilities | WARNING |
| `Launch Package Management Process in Container` | `apt-get`, `yum`, `pip` inside a running container | ERROR |

---

## 🔧 Installing Falco

```bash
# Install via Helm (recommended — uses eBPF driver)
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

helm install falco falcosecurity/falco \
  --namespace falco \
  --create-namespace \
  --set driver.kind=ebpf \                     # use eBPF (preferred)
  --set falcosidekick.enabled=true \            # output forwarder
  --set falcosidekick.webui.enabled=true \      # web UI for alerts
  --set "falcosidekick.config.slack.webhookurl=https://hooks.slack.com/..."

# Check Falco is running
kubectl get pods -n falco
kubectl logs -n falco daemonset/falco -f | grep -v "syscall_enter"  # filter noise
```

---

## 📋 Writing Custom Rules

Falco rules use a simple YAML DSL. Once you know what's normal for your environment, you write rules to detect deviations.

### Rule Structure
```yaml
# A rule has: condition (what to match), output (what to log), priority
- rule: Payment Service Unexpected Outbound Connection
  desc: |
    Payment service should only connect to our database and Stripe.
    Any other outbound connection is suspicious.
  condition: >
    outbound
    and container.image.repository = "registry.company.com/payment-service"
    and not (
      fd.sip = "10.0.0.0/8"               or   # internal network
      fd.sip in (payment_allowed_ips)           # stripe, etc.
    )
  output: >
    Unexpected outbound connection from payment service
    (connection=%fd.name
     container=%container.id
     image=%container.image.repository
     user=%user.name
     namespace=%k8s.ns.name
     pod=%k8s.pod.name)
  priority: CRITICAL
  tags: [payment, network, pci-dss]

# Define macros (reusable conditions)
- macro: outbound
  condition: >
    (evt.type in (sendto, sendmsg, send)
    and evt.dir => <
    and fd.typechar = 4
    and fd.connected = true)

# Define lists (reusable sets of values)
- list: payment_allowed_ips
  items:
  - "52.89.214.0/24"    # Stripe IPs
  - "54.187.216.72/29"
  - "10.0.0.0/8"        # Internal
```

### More Custom Rule Examples
```yaml
# Alert when someone tries to read Kubernetes Service Account tokens
- rule: Service Account Token Access
  desc: A process other than the expected app is reading the SA token
  condition: >
    open_read
    and fd.name startswith /var/run/secrets/kubernetes.io/serviceaccount
    and not proc.name in (app_processes)
  output: >
    Service account token read
    (process=%proc.name
     file=%fd.name
     container=%container.id
     pod=%k8s.pod.name
     namespace=%k8s.ns.name)
  priority: WARNING

- list: app_processes
  items: [payment-service, java, python3, node]

# Alert on any privilege escalation attempt
- rule: SUID/SGID Execution
  desc: SUID or SGID binary executed — common privilege escalation
  condition: >
    execve
    and evt.rawres >= 0
    and (proc.suid = true or proc.sgid = true)
    and container
  output: >
    SUID/SGID binary executed
    (binary=%proc.exepath
     args=%proc.args
     parent=%proc.pname
     container=%container.id
     pod=%k8s.pod.name)
  priority: ERROR
```

---

## 🔧 Routing Alerts with Falcosidekick

Falcosidekick forwards Falco alerts to 50+ destinations. Install it alongside Falco:

```yaml
# In your falco helm values
falcosidekick:
  enabled: true
  config:
    slack:
      webhookurl: "https://hooks.slack.com/services/..."
      minimumpriority: "warning"     # only send WARNING and above
      messageformat: |
        🚨 *Falco Alert* in `{{.OutputFields.k8s.ns.name}}`
        *Rule:* {{.Rule}}
        *Pod:* {{.OutputFields.k8s.pod.name}}
        *Message:* {{.Output}}

    pagerduty:
      routingkey: "<pagerduty-key>"
      minimumpriority: "critical"    # only page for CRITICAL

    elasticsearch:
      hostport: "http://elasticsearch.logging:9200"
      index: falco
      minimumpriority: "notice"      # log everything from NOTICE up

    loki:
      hostport: "http://loki.monitoring:3100"
      minimumpriority: "notice"
```

---

## 📊 Falco Output — What an Alert Looks Like

```json
{
  "output": "23:14:55.123456789: Warning Terminal shell in container (user=root user_loginuid=-1 k8s.ns=production k8s.pod=nginx-7d4b9-xk2p container=abc123def456 shell=bash parent=runc cmdline=bash -i image=nginx:latest)",
  "priority": "WARNING",
  "rule": "Terminal shell in container",
  "time": "2025-01-15T23:14:55.123456789Z",
  "output_fields": {
    "container.id": "abc123def456",
    "container.image.repository": "nginx",
    "container.image.tag": "latest",
    "evt.time": 1705357895123456789,
    "k8s.ns.name": "production",
    "k8s.pod.name": "nginx-7d4b9-xk2p",
    "proc.cmdline": "bash -i",
    "proc.name": "bash",
    "user.name": "root"
  }
}
```

**When you see this:** Someone exec'd into an nginx pod and opened an interactive shell. This could be legitimate (ops debugging) or an attacker who found RCE in nginx. Either way, it's an event worth investigating.

---

## 📊 SRE Runbook: Responding to Falco Alerts

```bash
# 1. Alert fires: "Terminal shell in container" in production

# 2. Identify the pod
POD=nginx-7d4b9-xk2p
NAMESPACE=production

# 3. Check current processes inside the pod
kubectl exec $POD -n $NAMESPACE -- ps aux

# 4. Check recent command history (if possible)
kubectl exec $POD -n $NAMESPACE -- cat /root/.bash_history

# 5. Check network connections FROM this pod
# (if Cilium + Hubble)
hubble observe --pod $POD --namespace $NAMESPACE

# 6. If compromise confirmed: isolate the pod
# Apply a deny-all network policy to this specific pod
kubectl annotate pod $POD -n $NAMESPACE \
  network-policy=isolated

# 7. Capture forensic snapshot before killing
kubectl exec $POD -n $NAMESPACE -- ps auxf > /tmp/${POD}-processes.txt
kubectl exec $POD -n $NAMESPACE -- netstat -tunap > /tmp/${POD}-connections.txt
kubectl exec $POD -n $NAMESPACE -- find /tmp /var/tmp -type f -newer /tmp > /tmp/${POD}-modified-files.txt

# 8. Kill the pod (K8s will restart a clean one)
kubectl delete pod $POD -n $NAMESPACE

# 9. Review and patch the application that was exploited
```

---

## 🔍 Falco vs Other Runtime Security Tools

| | Falco | Aqua Security | Sysdig Secure | KubeArmor |
|---|---|---|---|---|
| **Type** | Detection | Detection + Prevention | Detection + Prevention | Enforcement (blocks) |
| **Cost** | Free | Paid | Paid | Free |
| **eBPF** | ✅ | ✅ | ✅ | ✅ |
| **Custom rules** | ✅ Full | ✅ | ✅ | ✅ |
| **Block syscalls** | ❌ Detect only | ✅ | ✅ | ✅ |
| **K8s-native** | ✅ | ✅ | ✅ | ✅ |
| **Best for** | Detect threats, alerts | Detect + block (enterprise) | Full CSPM + runtime | Zero-trust enforcement |

**Note:** Falco detects but does not block. For active blocking (preventing the shell exec from happening), use KubeArmor (sandbox project) or commercial tools built on Falco.
