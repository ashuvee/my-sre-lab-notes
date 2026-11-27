# K3s observability lab

## Architecture

```mermaid
flowchart TB
    Laptop[Local laptop] -->|ssh| Dev[dev-machine]
    Dev -->|kubectl| CP
    subgraph Cluster[K3s cluster]
        CP["cplane-01<br/>Prometheus · Grafana<br/>Prometheus Operator"]
        W1["node-01<br/>Loki · Kube State Metrics"]
        W2["node-02<br/>Alertmanager"]
    end
    CP --- W1
    CP --- W2
```

| Node | IP | Role |
| --- | --- | --- |
| `cplane-01` | `172.16.0.2` | Control plane |
| `node-01` | `172.16.0.3` | Worker |
| `node-02` | `172.16.0.4` | Worker |

Node Exporter runs on all three nodes. Pod locations are from the last inspection.

## Installation

Two Helm charts supply the monitoring stack. K3s was already available in the lab.

```mermaid
flowchart LR
    H[Helm] --> P[kube-prometheus-stack]
    H --> L[grafana/loki]
    P --> M[Prometheus]
    P --> G[Grafana]
    P --> A[Alertmanager]
    P --> E[Node Exporter]
    P --> S[Kube State Metrics]
    P --> O[Prometheus Operator]
    L --> K[Loki]
```

### 1. Prepare the namespace and repositories

Run on `dev-machine`.

```bash
kubectl create namespace monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 2. Install the charts

Reference commands for a new installation. Use the original values files and chart versions. These commands are not a verified shell-history export.

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring -f prometheus-values.yaml --wait --timeout 10m
```

```bash
helm upgrade --install loki grafana/loki \
  -n monitoring -f loki-values.yaml --wait --timeout 10m
```

### 3. Configuration

| Component | Storage | Storage class |
| --- | ---: | --- |
| Prometheus | 5 GiB | `local-path` |
| Grafana | 1 GiB | `local-path` |
| Loki | 5 GiB | `local-path` |
| **Total** | **11 GiB** | |

Storage sizes are verified from PVC output. Exact chart versions, retention settings and original values files require verification.

## Data flow

```mermaid
flowchart LR
    N[Node Exporter] -->|Metrics| P[Prometheus]
    K[Kubelet] -->|Metrics| P
    S[Kube State Metrics] -->|Metrics| P
    P -->|Alerts| A[Alertmanager]
    G[Grafana] -->|PromQL query| P
    C[Log collector] -.->|Logs| L[Loki]
    G -.->|LogQL query| L
```

Prometheus pulls metrics from targets. Grafana queries Prometheus. Dashed lines show log paths that are not verified. No log collector was detected.

| Tool | Function |
| --- | --- |
| Prometheus | Collect metrics and evaluate alert rules |
| Grafana | Display dashboards |
| Alertmanager | Route alert notifications |
| Node Exporter | Expose node metrics |
| Kube State Metrics | Expose Kubernetes object state |
| Prometheus Operator | Manage monitoring resources |
| Loki | Store and query logs |

## Local access

```mermaid
flowchart LR
    B[Browser] -->|localhost:9090| T[ssh tunnel]
    T --> D[dev-machine]
    D -->|kubectl port-forward| P[Prometheus Service]
```

**Terminal 1 — dev-machine**

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

**Terminal 2 — local laptop**

```bash
ssh -L [local_port]:[destination_host]:[destination_port] [user]@[ssh_server]
```

Keep both terminals open. Open [Prometheus](http://localhost:9090).

For Grafana, forward local port `3000` to service `monitoring-grafana`, port `80`, with the same two-stage method.

## Verification

Last inspection: 3 ready nodes, 9 running monitoring pods, 3 bound PVCs.

```bash
kubectl get nodes
kubectl get pods -n monitoring -o wide
kubectl get pvc -n monitoring
helm list -A
helm get values monitoring -n monitoring
helm get values loki -n monitoring
```

Check the Loki release name in `helm list -A` before you retrieve its values. Local-path storage does not replicate data between nodes.

## Practice status

- [x] Scrape status with `up`
- [x] Label filters and unit conversion
- [x] Node memory utilization
- [ ] Aggregation: `avg`, `max`, `min`
- [ ] Metric types and `rate()`
- [ ] Log collection and LogQL
- [ ] Application metrics, SLOs and alerts

Last successful query:

```promql
(node_memory_MemTotal_bytes-node_memory_MemAvailable_bytes)/node_memory_MemTotal_bytes*100
```

| Node | Memory utilization |
| --- | ---: |
| `cplane-01` | 49.06% |
| `node-01` | 15.08% |
| `node-02` | 13.35% |
