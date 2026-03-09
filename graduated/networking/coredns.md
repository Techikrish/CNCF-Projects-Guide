# 🌐 CoreDNS

> **Maturity:** 🟢 Graduated | **Category:** DNS Server
> **Language:** Go | **License:** Apache 2.0

---

## 🧠 What Is CoreDNS?

CoreDNS is the **DNS server for Kubernetes**. Every pod in a Kubernetes cluster uses CoreDNS to resolve service names. When your app code connects to `payment-service.production.svc.cluster.local`, CoreDNS translates that to the ClusterIP of the payment-service Service. Without CoreDNS, service discovery doesn't work.

CoreDNS replaced kube-dns as the default K8s DNS since Kubernetes 1.13. It's a general-purpose DNS server, but the Kubernetes community adopted it for its plugin-based architecture.

---

## 🏗️ Kubernetes DNS Naming

```
Service DNS name pattern:
<service-name>.<namespace>.svc.<cluster-domain>

Examples:
payment-service.production.svc.cluster.local
postgres.databases.svc.cluster.local
redis.cache.svc.cluster.local

# Short name resolution (from within same namespace)
# If your pod is in "production" namespace:
payment-service         → resolves to payment-service.production.svc.cluster.local
payment-service.staging → resolves to payment-service.staging.svc.cluster.local

# Pod DNS names
10-244-1-5.production.pod.cluster.local  (hyphen notation of pod IP)
```

---

## 🔧 CoreDNS Configuration (Corefile)

```bash
# View current CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml
```

```
# Default Corefile
.:53 {
    errors
    health {
       lameduck 5s       # health endpoint for K8s probes
    }
    ready                # readiness endpoint
    kubernetes cluster.local in-addr.arpa ip6.arpa {
       pods insecure
       fallthrough in-addr.arpa ip6.arpa
       ttl 30            # DNS TTL for K8s records
    }
    prometheus :9153     # metrics endpoint
    forward . /etc/resolv.conf {
       max_concurrent 1000   # forward to upstream DNS (node's resolver)
    }
    cache 30             # cache responses for 30 seconds
    loop                 # detect forwarding loops
    reload               # auto-reload Corefile changes
    loadbalance          # round-robin DNS for multiple A records
}
```

---

## 🔧 Common CoreDNS Customizations

### Forward Specific Domains to Internal DNS

```
# Add to Corefile for split-horizon DNS
# Resolve company.internal through your internal DNS server
company.internal:53 {
    errors
    forward . 10.0.0.2 10.0.0.3    # your internal DNS servers
    cache 30
}

# Everything else goes to upstream
.:53 {
    forward . 8.8.8.8 8.8.4.4
    cache 30
}
```

```bash
# Apply CoreDNS config change
kubectl edit configmap coredns -n kube-system
# CoreDNS auto-reloads (the "reload" plugin watches for changes)
# Or restart to force:
kubectl rollout restart deployment/coredns -n kube-system
```

### Stub Zones (for Multi-Cluster)

```
# Cluster A CoreDNS: forward cluster-b DNS to Cluster B's CoreDNS
cluster-b.local:53 {
    forward . <cluster-b-coredns-ip>
    cache 30
}
```

---

## 📊 Debugging DNS Issues

DNS problems are common and hard to diagnose. Here's the systematic approach:

```bash
# 1. Is DNS working at all?
kubectl run dns-test --rm -it --image=busybox:1.35 -- \
  nslookup kubernetes.default.svc.cluster.local
# Should return the ClusterIP of kubernetes service

# 2. Can you resolve your specific service?
kubectl run dns-test --rm -it --image=busybox:1.35 -- \
  nslookup payment-service.production.svc.cluster.local

# 3. Check CoreDNS pods are healthy
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns

# 4. Check DNS resolution from inside a real pod
kubectl exec -it payment-service-7d4b9-xk2p -n production -- \
  nslookup postgres.databases.svc.cluster.local

# 5. Check /etc/resolv.conf in the pod
kubectl exec -it payment-service-7d4b9-xk2p -n production -- cat /etc/resolv.conf
# Should contain: nameserver <CoreDNS ClusterIP>
# And: search production.svc.cluster.local svc.cluster.local cluster.local

# 6. CoreDNS metrics in Prometheus
# coredns_dns_requests_total — total queries
# coredns_dns_responses_total — responses (check SERVFAIL rate)
# coredns_forward_requests_total — forwarded queries
```

---

## ⚠️ Common DNS Problems

**DNS 5-second delays:** This is a well-known kernel race condition (conntrack) that causes DNS queries to fail and retry after 5 seconds. Fix:

```yaml
# In CoreDNS Corefile, add:
.:53 {
    ...
    ready
    cache 30
}

# In your pods, configure DNS policy:
# dnsConfig.options allows setting ndots
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "3"    # default is 5, reducing it avoids unnecessary search list queries
    - name: single-request-reopen  # workaround for conntrack bug
```

**CoreDNS OOM:** In large clusters with many services, CoreDNS can OOM. Increase resources:
```yaml
# In CoreDNS deployment
resources:
  limits:
    memory: 512Mi    # default is 170Mi — increase for large clusters
```
