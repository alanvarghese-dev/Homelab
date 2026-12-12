# ☸️ Clusters Directory (`clusters/`)

This directory contains the root GitOps entrypoints for **Flux CD (v2)** across each Kubernetes cluster environment.

---

## 🏗 Directory Architecture

```text
clusters/
├── README.md                      # This documentation guide
├── k3s/                           # k3s cluster GitOps root
│   ├── kustomization.yaml         # Aggregates flux-system, apps.yaml, monitoring.yaml
│   ├── apps.yaml                  # Flux Kustomization -> ./apps/staging (with SOPS/Age)
│   ├── monitoring.yaml            # Flux Kustomizations -> ./monitoring/{controllers,configs}/staging
│   └── flux-system/               # Flux toolkit components & Git sync manifests
│       ├── gotk-components.yaml
│       ├── gotk-sync.yaml
│       └── kustomization.yaml
├── talos/                         # Talos Linux cluster GitOps root
│   ├── kustomization.yaml         # Aggregates flux-system, apps.yaml, monitoring.yaml
│   ├── apps.yaml                  # Flux Kustomization -> ./apps/staging (with SOPS/Age)
│   ├── monitoring.yaml            # Flux Kustomizations -> ./monitoring/{controllers,configs}/staging
│   └── flux-system/               # Flux toolkit components & Git sync manifests
│       ├── gotk-components.yaml
│       ├── gotk-sync.yaml
│       └── kustomization.yaml
└── rancher/                       # Reserved placeholder for Rancher cluster manifests
```

---

## 🔄 Flux CD Sync Hierarchy

Both `k3s` and `talos` follow the same multi-Kustomization reconciliation hierarchy:

```mermaid
flowchart TD
    Git["GitRepository: flux-system<br/>ssh://git@github.com/alanvarghese-dev/homelab<br/>branch: main (interval: 1m)"]

    Root["Kustomization: flux-system<br/>Path: ./clusters/k3s or ./clusters/talos<br/>Interval: 10m | Prune: true"]

    Apps["Kustomization: apps<br/>Path: ./apps/staging<br/>Interval: 1m | Prune: true | SOPS: sops-age"]

    MonCtrl["Kustomization: monitoring-controllers<br/>Path: ./monitoring/controllers/staging<br/>Interval: 1m | Prune: true"]

    MonCfg["Kustomization: monitoring-configs<br/>Path: ./monitoring/configs/staging<br/>Interval: 1m | Prune: true"]

    Git --> Root
    Root --> Apps
    Root --> MonCtrl
    Root --> MonCfg
```

### Sync Definitions
- **Root Sync (`flux-system/gotk-sync.yaml`)**: Polls `main` every `1m` via `GitRepository/flux-system` and reconciles the cluster root (`./clusters/k3s` or `./clusters/talos`) every `10m`.
- **Applications (`apps.yaml`)**: Reconciles `./apps/staging` every `1m` (`prune: true`) and decrypts SOPS-encrypted secrets using the `sops-age` secret in `flux-system`.
- **Monitoring (`monitoring.yaml`)**: Reconciles `./monitoring/controllers/staging` (`monitoring-controllers`) and `./monitoring/configs/staging` (`monitoring-configs`) every `1m` (`prune: true`).

---

## 🔐 SOPS Decryption Prerequisite

Because `apps.yaml` enables SOPS decryption (`secretRef.name: sops-age`), each cluster must have the `sops-age` secret created in the `flux-system` namespace before encrypted secrets (e.g., Homarr and Linkding secrets) can reconcile:

```bash
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=./age.agekey
```

---

## 🚀 Bootstrapping a Cluster

Example Flux bootstrap command for a cluster root (replace `<cluster>` with `k3s` or `talos`):

```bash
flux bootstrap github \
  --owner=alanvarghese-dev \
  --repository=homelab \
  --branch=main \
  --path=clusters/<cluster> \
  --personal
```

---

## 🛠 Useful Flux Operations

```bash
# View all Flux sources, kustomizations, and helmreleases
flux get all -A

# Force immediate Git pull and reconciliation
flux reconcile source git flux-system
flux reconcile kustomization apps --with-source
flux reconcile kustomization monitoring-controllers --with-source

# Suspend / resume reconciliation during maintenance
flux suspend kustomization apps
flux resume kustomization apps
```
