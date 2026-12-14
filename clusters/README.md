# ☸️ Clusters Directory (`clusters/`)

This directory contains the root GitOps entrypoints for **Flux CD (v2)** across each Kubernetes cluster environment.

---

## 🏗 Directory Architecture

```text
clusters/
├── README.md                      # This documentation guide
├── k3s/                           # k3s cluster GitOps root
│   ├── kustomization.yaml         # Aggregates flux-system, apps.yaml, monitoring.yaml, infrastructure.yaml
│   ├── apps.yaml                  # Flux Kustomization -> ./apps/staging (with SOPS/Age)
│   ├── infrastructure.yaml        # Flux Kustomization -> ./infrastructure/networking/cloudflared/k3s (SOPS/Age)
│   ├── monitoring.yaml            # Flux Kustomization -> ./monitoring/controllers/staging
│   └── flux-system/               # Flux toolkit components & Git sync manifests
│       ├── gotk-components.yaml
│       ├── gotk-sync.yaml
│       └── kustomization.yaml
├── talos/                         # Talos Linux cluster GitOps root
│   ├── kustomization.yaml         # Aggregates flux-system, apps.yaml, monitoring.yaml, infrastructure.yaml
│   ├── apps.yaml                  # Flux Kustomization -> ./apps/staging (dependsOn: infrastructure-controllers, SOPS/Age)
│   ├── infrastructure.yaml        # Flux Kustomizations -> ./infrastructure/{controllers/staging,networking/cloudflared/talos}
│   ├── monitoring.yaml            # Flux Kustomization -> ./monitoring/controllers/staging
│   └── flux-system/               # Flux toolkit components & Git sync manifests
│       ├── gotk-components.yaml
│       ├── gotk-sync.yaml
│       └── kustomization.yaml
└── rancher/                       # Reserved placeholder for Rancher cluster manifests
```

---

## 🔄 Flux CD Sync Hierarchy

Both `k3s` and `talos` share the same Git source and core workload reconciliation model, with Talos additionally deploying the Traefik ingress controller:

```mermaid
flowchart TD
    Git["GitRepository: flux-system<br/>ssh://git@github.com/alanvarghese-dev/homelab<br/>branch: main (interval: 1m)"]

    Root["Kustomization: flux-system<br/>Path: ./clusters/k3s or ./clusters/talos<br/>Interval: 10m | Prune: true | SOPS: sops-age"]

    InfraCtrl["Kustomization: infrastructure-controllers (Talos only)<br/>Path: ./infrastructure/controllers/staging<br/>Interval: 1m | Prune: true"]

    InfraNet["Kustomization: infrastucture-networking (k3s) / infrastructure-networking (Talos)<br/>Path: ./infrastructure/networking/cloudflared/{k3s,talos}<br/>Interval: 1m | Prune: true | SOPS: sops-age"]

    Apps["Kustomization: apps<br/>Path: ./apps/staging<br/>Interval: 1m | Prune: true | SOPS: sops-age"]

    MonCtrl["Kustomization: monitoring-controllers<br/>Path: ./monitoring/controllers/staging<br/>Interval: 1m | Prune: true"]

    Git --> Root
    Root --> InfraCtrl
    Root --> InfraNet
    Root --> Apps
    Root --> MonCtrl
    InfraCtrl -.->|dependsOn on Talos| Apps
```

### Sync Definitions
- **Root Sync (`flux-system/gotk-sync.yaml`)**: Polls `main` every `1m` via `GitRepository/flux-system` and reconciles the cluster root (`./clusters/k3s` or `./clusters/talos`) every `10m` with SOPS/Age decryption (`sops-age`).
- **Infrastructure (`infrastructure.yaml`)**:
  - **k3s**: Reconciles `./infrastructure/networking/cloudflared/k3s` (`infrastucture-networking`) every `1m` (`prune: true`) with SOPS/Age decryption.
  - **Talos**: Reconciles `./infrastructure/controllers/staging` (`infrastructure-controllers`) and `./infrastructure/networking/cloudflared/talos` (`infrastructure-networking`, SOPS/Age) every `1m` (`prune: true`).
- **Applications (`apps.yaml`)**: Reconciles `./apps/staging` every `1m` (`prune: true`) with SOPS/Age decryption (`sops-age`). On Talos, it declares `dependsOn: [infrastructure-controllers]`.
- **Monitoring (`monitoring.yaml`)**: Reconciles `./monitoring/controllers/staging` (`monitoring-controllers`) every `1m` (`prune: true`).

---

## 🔐 SOPS Decryption Prerequisite

Because `flux-system`, `apps.yaml`, and `infrastructure.yaml` enable SOPS decryption (`secretRef.name: sops-age`), each cluster must have the `sops-age` secret created in the `flux-system` namespace before encrypted secrets (Homarr, Linkding, and Cloudflare Tunnel credentials) can reconcile:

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
