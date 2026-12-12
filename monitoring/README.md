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
│           └── kustomization.yaml             # References ../../base/kube-prometheus-stack/
└── configs/                                   # Custom dashboards, alerts, and scrapes
    ├── base/                                  # Reserved for base monitoring configs
    └── staging/                               # Synced by Flux Kustomization 'monitoring-configs'
```

---

## 🔄 Flux CD Reconciliation

Both [`clusters/k3s/monitoring.yaml`](../clusters/k3s/monitoring.yaml) and [`clusters/talos/monitoring.yaml`](../clusters/talos/monitoring.yaml) define two Flux `Kustomization` resources:

1. **`monitoring-controllers`**: Reconciles `./monitoring/controllers/staging` every `1m` (`prune: true`), deploying the `kube-prometheus-stack` `HelmRepository` and `HelmRelease`.
2. **`monitoring-configs`**: Reconciles `./monitoring/configs/staging` every `1m` (`prune: true`) for custom `PrometheusRule`, `ServiceMonitor`, and dashboard ConfigMap resources.

---

## ⚙️ `kube-prometheus-stack` Configuration

Defined in [`controllers/base/kube-prometheus-stack/release.yaml`](controllers/base/kube-prometheus-stack/release.yaml):
- **Chart**: `kube-prometheus-stack` version `95.0` from `https://prometheus-community.github.io/helm-charts`
- **Reconciliation Interval**: `30m` (chart fetch interval `12h`)
- **CRDs**: `install.crds: Create`, `upgrade.crds: CreateReplace`
- **Drift Detection**: Enabled (ignoring `/metadata/annotations/prometheus-operator-validated` on `PrometheusRule` resources)
- **Grafana**: Admin credentials configured under `spec.values.grafana`

---

## 🌐 Accessing Grafana & Prometheus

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

# Check monitoring pods
kubectl get pods -n monitoring

# Validate Kustomize manifests locally
kubectl kustomize monitoring/controllers/staging
```
