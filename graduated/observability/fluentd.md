# 📋 Fluentd

> **Maturity:** 🟢 Graduated | **Category:** Log Collection & Routing
> **Language:** Ruby/C | **License:** Apache 2.0 | **Created by:** Treasure Data (2011)

---

## 🧠 What Is Fluentd?

Fluentd collects logs from everywhere (containers, system logs, application files) and routes them to storage backends (Elasticsearch, Loki, S3, CloudWatch, Splunk). It's the **glue layer in log pipelines**.

In Kubernetes, Fluentd runs as a DaemonSet — one pod per node — reading every container's logs from `/var/log/containers/` and forwarding them. It enriches logs with Kubernetes metadata (pod name, namespace, labels) automatically.

**Fluentd vs Fluent Bit:** Fluent Bit is the lightweight C version of Fluentd. Use Fluent Bit as the per-node collector (low memory) and optionally Fluentd as an aggregator for complex routing logic. The EFK stack is Elasticsearch + Fluentd + Kibana.

---

## 🏗️ How It Works

```
Container on Node
  └── writes to stdout/stderr
        └── saved to /var/log/containers/<pod>_<ns>_<container>-<id>.log by container runtime

Fluentd DaemonSet (on the same node)
  └── tail plugin: reads /var/log/containers/*.log
  └── kubernetes_metadata plugin: adds pod/namespace/label info
  └── filter plugins: parse JSON, add fields, drop noise
  └── output plugins: forward to Elasticsearch/Loki/S3/etc
```

---

## 🔧 Installation via Helm

```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm install fluentd fluent/fluentd \
  --namespace logging \
  --create-namespace \
  --values fluentd-values.yaml
```

---

## 🔧 Fluentd Configuration

```yaml
# fluentd-values.yaml or ConfigMap
# Collect K8s container logs + send to Elasticsearch

fileConfigs:
  01_sources.conf: |
    <source>
      @type tail
      @id in_tail_container_logs
      path /var/log/containers/*.log
      pos_file /var/log/fluentd-containers.log.pos
      tag raw.kubernetes.*
      read_from_head false
      <parse>
        @type multi_format
        <pattern>
          format json
          time_key time
          time_format %Y-%m-%dT%H:%M:%S.%N%:z
        </pattern>
        <pattern>
          format /^(?<time>.+) (?<stream>stdout|stderr)( (?<logtag>.))? (?<log>.*)$/
          time_format %Y-%m-%dT%H:%M:%S.%N%:z
        </pattern>
      </parse>
    </source>

  02_filters.conf: |
    # Add Kubernetes pod metadata to every log entry
    <filter raw.kubernetes.**>
      @type kubernetes_metadata
      @id filter_kube_metadata
      skip_labels false
      skip_container_metadata false
      annotation_match []
    </filter>

    # Parse structured application logs (JSON)
    <filter raw.kubernetes.**>
      @type parser
      key_name log
      reserve_data true
      remove_key_name_field false
      <parse>
        @type multi_format
        <pattern>
          format json
        </pattern>
        <pattern>
          format none     # fallback: keep as plain string
        </pattern>
      </parse>
    </filter>

    # Drop health check logs (too noisy)
    <filter raw.kubernetes.**>
      @type grep
      <exclude>
        key log
        pattern /GET \/health|GET \/ready|GET \/metrics/
      </exclude>
    </filter>

  03_outputs.conf: |
    # Send everything to Elasticsearch
    <match raw.kubernetes.**>
      @type elasticsearch
      @id out_es
      host elasticsearch.logging.svc
      port 9200
      logstash_format true          # creates daily indices: logstash-2025.01.15
      logstash_prefix k8s-logs
      <buffer>
        @type file
        path /var/log/fluentd-buffers/kubernetes.system.buffer
        flush_mode interval
        retry_type exponential_backoff
        flush_interval 5s
        retry_forever false
        retry_max_interval 30
        chunk_limit_size 2M
        queue_limit_length 8
        overflow_action block
      </buffer>
    </match>

    # Or send to Loki (Grafana ecosystem)
    <match raw.kubernetes.**>
      @type loki
      url "http://loki.monitoring.svc:3100"
      extra_labels {"cluster": "production-us-east-1"}
      label_keys "$kubernetes['namespace_name'],$kubernetes['pod_name'],$kubernetes['container_name']"
      <buffer>
        flush_interval 10s
        flush_at_shutdown true
        chunk_limit_size 1m
      </buffer>
    </match>
```

---

## 💡 Fluentd vs Fluent Bit vs Vector

| | Fluentd | Fluent Bit | Vector |
|---|---|---|---|
| **Memory** | ~60MB | ~1MB | ~5MB |
| **Language** | Ruby/C | C | Rust |
| **Plugins** | 1000+ | 100+ | 50+ |
| **Complex routing** | ✅ Best | Limited | ✅ Good |
| **Best for** | Complex pipelines, aggregator | Node-level collector | Modern replacement |

**Recommended architecture:** Fluent Bit as per-node DaemonSet (minimal resource usage) → Fluentd aggregator (for complex routing, transformation) → Storage.
