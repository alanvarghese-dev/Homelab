# 📊 Monitoring Directory (`monitoring/`)

This directory manages cluster observability using **`kube-prometheus-stack`** (Prometheus, Alertmanager, Grafana, node-exporter, and kube-state-metrics), deployed declaratively via Flux CD (`HelmRepository` + `HelmRelease`).

---

## 🏗 Directory Architecture

```text
monitoring/
├── README.md                                  # This documentation guide
├── controllers/                               # Monitoring operators & Helm releases
│   ├── base/
│   │   └── kube-prometheus-stack/
│   │       ├── kustomization.yaml             # Aggregates namespace, repository, release
│   │       ├── namespace.yaml                 # 'monitoring' namespace
│   │       ├── repository.yaml                # HelmRepository (prometheus-community)
│   │       └── release.yaml                   # HelmRelease kube-prometheus-stack v95.0
│   └── staging/
│       ├── kustomization.yaml                 # Targets kube-prometheus-stack overlay
│       └── kube-prometheus-stack/
│           ├── ingress.yaml                   # Traefik Ingress for Grafana (k3s & talos hosts)
│           └── kustomization.yaml             # References ../../base/kube-prometheus-stack/
└── configs/                                   # Reserved for custom dashboards, alerts, and scrapes
    ├── base/                                  # Reserved for base monitoring configs
    └── staging/                               # Reserved for staging monitoring configs
```

---

## 🔄 Flux CD Reconciliation

Both [`clusters/k3s/monitoring.yaml`](../clusters/k3s/monitoring.yaml) and [`clusters/talos/monitoring.yaml`](../clusters/talos/monitoring.yaml) define the `monitoring-controllers` Flux `Kustomization`:

- **`monitoring-controllers`**: Reconciles `./monitoring/controllers/staging` every `1m` (`prune: true`), deploying the `kube-prometheus-stack` `HelmRepository` and `HelmRelease`.
- **`configs/`**: Reserved for future `PrometheusRule`, `ServiceMonitor`, and dashboard ConfigMap resources once wired into `monitoring.yaml`.

---

## ⚙️ `kube-prometheus-stack` Configuration

Defined in [`controllers/base/kube-prometheus-stack/release.yaml`](controllers/base/kube-prometheus-stack/release.yaml) and [`repository.yaml`](controllers/base/kube-prometheus-stack/repository.yaml):
- **HelmRepository**: `https://prometheus-community.github.io/helm-charts` (`24h` sync interval)
- **Chart**: `kube-prometheus-stack` version `95.0` (chart fetch interval `12h`)
- **Reconciliation Interval**: `30m`
- **CRDs**: `install.crds: Create`, `upgrade.crds: CreateReplace`
- **Drift Detection**: Enabled (ignoring `/metadata/annotations/prometheus-operator-validated` on `PrometheusRule` resources)
- **Grafana**: Admin credentials configured under `spec.values.grafana`

---

## 🌐 Accessing Grafana & Prometheus

### 1. Grafana Ingress (Staged)

[`controllers/staging/kube-prometheus-stack/ingress.yaml`](controllers/staging/kube-prometheus-stack/ingress.yaml) defines a `traefik` Ingress for `kube-prometheus-stack-grafana` (port `80`):
- `https://grafana-k3s.alanvarghese.dev`
- `https://grafana-talos.alanvarghese.dev`

> [!NOTE]
> [`controllers/staging/kube-prometheus-stack/kustomization.yaml`](controllers/staging/kube-prometheus-stack/kustomization.yaml) currently includes `../../base/kube-prometheus-stack/` only; add `ingress.yaml` to its `resources` list to apply the Grafana Ingress via Flux.

### 2. Local Port-Forwarding

Use `kubectl port-forward` to access the monitoring UIs locally:

```bash
# Grafana -> http://localhost:3000
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80

# Prometheus -> http://localhost:9090
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090

# Alertmanager -> http://localhost:9093
kubectl port-forward -n monitoring svc/kube-prometheus-stack-alertmanager 9093:9093
```

---

## 🛠 Useful Commands

```bash
# Check HelmRelease and HelmRepository status
flux get helmreleases -n monitoring
flux get sources helm -n monitoring

# Check monitoring pods and ingresses
kubectl get pods,ingress -n monitoring

# Validate Kustomize manifests locally
kubectl kustomize monitoring/controllers/staging
```
