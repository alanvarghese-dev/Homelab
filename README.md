# 🏠 Kubernetes Homelab

[![Kubernetes](https://img.shields.io/badge/Kubernetes-k3s_%7C_Talos-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Flux CD](https://img.shields.io/badge/GitOps-Flux_CD_v2-5B52FF?style=flat&logo=flux&logoColor=white)](https://fluxcd.io/)
[![Kustomize](https://img.shields.io/badge/Manifests-Kustomize-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kustomize.io/)
[![Helm](https://img.shields.io/badge/Charts-Helm-0F1689?style=flat&logo=helm&logoColor=white)](https://helm.sh/)
[![Traefik](https://img.shields.io/badge/Ingress-Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white)](https://traefik.io/)
[![Cloudflare](https://img.shields.io/badge/Tunnel-cloudflared-F38020?style=flat&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
[![SOPS](https://img.shields.io/badge/Secrets-SOPS_%2B_Age-35495E?style=flat)](https://getsops.io/)
[![Prometheus](https://img.shields.io/badge/Monitoring-kube--prometheus--stack-E6522C?style=flat&logo=prometheus&logoColor=white)](https://github.com/prometheus-community/helm-charts)
[![Mise](https://img.shields.io/badge/Toolchain-Mise-FFA000?style=flat)](https://mise.jdx.dev/)

A declarative, GitOps-driven Kubernetes homelab managed with **Flux CD v2**, **Kustomize**, **Helm**, **Traefik**, **Cloudflare Tunnels**, and **SOPS + Age**. Designed to run consistently across **k3s** and **Talos Linux** clusters with reproducible tooling via **DevContainer** and **Mise**.

---

## 📑 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Clusters](#-clusters)
- [Infrastructure & Ingress](#-infrastructure--ingress)
- [Deployed Applications](#-deployed-applications)
- [Monitoring Stack](#-monitoring-stack)
- [Secrets Management (SOPS + Age)](#-secrets-management-sops--age)
- [Repository Structure](#-repository-structure)
- [Quickstart & Tooling Setup](#-quickstart--tooling-setup)
- [Accessing Services](#-accessing-services)
- [Day-2 Operations](#-day-2-operations)
- [Adding New Applications](#-adding-new-applications)
- [Roadmap](#-roadmap)

---

## 🏗 Architecture Overview

```mermaid
flowchart TD
    subgraph Git ["GitHub Repository (main branch)"]
        Repo["alanvarghese-dev/homelab"]
        ClusterK3s["clusters/k3s/"]
        ClusterTalos["clusters/talos/"]
        InfraNet["infrastructure/networking/cloudflared/"]
        InfraCtrl["infrastructure/controllers/staging/"]
        AppsStaging["apps/staging/"]
        MonControllers["monitoring/controllers/staging/"]
    end

    subgraph Flux ["Flux CD v2 (flux-system namespace)"]
        SC["source-controller<br/>(GitRepository: flux-system, 1m)"]
        KC["kustomize-controller<br/>(flux-system, 10m, SOPS/Age)"]
        KCInfraCtrl["Kustomization: infrastructure-controllers<br/>(Talos only, 1m, prune: true)"]
        KCInfraNet["Kustomization: infrastructure-networking<br/>(1m, prune: true, SOPS/Age)"]
        KCApps["Kustomization: apps<br/>(1m, prune: true, SOPS/Age)"]
        KCMonCtrl["Kustomization: monitoring-controllers<br/>(1m, prune: true)"]
        HC["helm-controller<br/>(Traefik & kube-prometheus-stack)"]
    end

    subgraph Workloads ["Cluster Workloads"]
        CF["cloudflared<br/>(cloudflared namespace, 2 replicas)"]
        Traefik["Traefik Ingress Controller<br/>(*.alanvarghese.dev)"]
        Apps["Applications<br/>audio-bookshelf | homarr | linkding | mealie | wallabag"]
        Mon["Monitoring<br/>monitoring namespace (Prometheus, Grafana, Alertmanager)"]
    end

    Repo --> SC
    SC --> KC
    KC --> ClusterK3s
    KC --> ClusterTalos
    KC --> KCInfraCtrl
    KC --> KCInfraNet
    KC --> KCApps
    KC --> KCMonCtrl
    KCInfraCtrl -->|Talos| HC --> Traefik
    KCInfraNet -->|Decrypted via sops-age| CF
    KCApps -->|Decrypted via sops-age| Apps
    KCMonCtrl --> HC --> Mon
    CF --> Traefik --> Apps
```

Both active cluster roots ([`clusters/k3s/`](clusters/k3s/) and [`clusters/talos/`](clusters/talos/)) reconcile the shared application overlays (`./apps/staging`), monitoring controllers (`./monitoring/controllers/staging`), and cluster-specific Cloudflare Tunnel overlays (`./infrastructure/networking/cloudflared/<cluster>`), with automatic pruning (`prune: true`). Talos additionally reconciles `./infrastructure/controllers/staging` for Traefik, and `apps` depends on `infrastructure-controllers`.

---

## ☸️ Clusters

| Cluster Root | Target Runtime | Sync Path | Infrastructure | Apps Overlay | Monitoring | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[k3s](clusters/k3s/)** | k3s | `./clusters/k3s` | `cloudflared/k3s` | `./apps/staging` | `./monitoring/controllers/staging` | Active |
| **[Talos](clusters/talos/)** | Talos Linux | `./clusters/talos` | `controllers/staging` + `cloudflared/talos` | `./apps/staging` | `./monitoring/controllers/staging` | Active |
| **[Rancher](clusters/rancher/)** | Rancher | — | — | — | — | Reserved |

See the [Clusters Guide](clusters/README.md) for Flux sync hierarchy, bootstrap commands, and operations.

---

## 🌐 Infrastructure & Ingress

Cluster networking and ingress controllers are managed under [`infrastructure/`](infrastructure/):

- **Cloudflare Tunnel (`infrastructure/networking/cloudflared/`)**: Runs 2 replicas of `cloudflare/cloudflared:latest` in the `cloudflared` namespace per cluster (`k3s-tunnel` and `talos-tunnel`), routing wildcard `*.alanvarghese.dev` traffic to `http://traefik.kube-system.svc.cluster.local:80` using SOPS-encrypted `tunnel-credentials` secrets.
- **Ingress Controller (`infrastructure/controllers/`)**: Defines the `traefik` HelmRepository and `HelmRelease` (`traefik` chart `v43.3.0` targeting the `traefik` namespace with a `ClusterIP` service) for clusters that do not ship a built-in ingress controller (such as Talos).
- **Cluster Configs (`infrastructure/config/`)**: Reserved (`base/`, `k3s/`, `talos/`) for shared cluster-wide infrastructure configuration.

See the [Infrastructure Guide](infrastructure/README.md) for full details.

---

## 📦 Deployed Applications

All applications are defined using Kustomize bases under [`apps/base/`](apps/base/) and deployed with `traefik` Ingresses via [`apps/staging/`](apps/staging/):

| Application | Namespace | Image | Port | Ingress Hosts (`*.alanvarghese.dev`) | Persistent Storage | Docs |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- |
| **Audiobookshelf** | `audio-bookshelf` | `ghcr.io/advplyr/audiobookshelf:latest` | `3005/TCP` | `audio-k3s`, `audio-talos` | `3 × 1Gi` (`/config`, `/metadata`, `/audiobooks`) | [Guide](apps/base/Audio-bookshelf/README.md) |
| **Homarr** | `homarr` | `ghcr.io/homarr-labs/homarr:latest` | `7575/TCP` | `homarr-k3s`, `homarr-talos` | `3 × 1Gi` (`/app/data/configs`, `/app/database`, `/app/public/icons`) | [Guide](apps/base/homarr/README.md) |
| **Linkding** | `linkding` | `sissbruecker/linkding:1.31.0` | `9090/TCP` | `linkding-k3s`, `linkding-talos` | `1Gi` (`/etc/linkding/data`) | [Guide](apps/base/linkding/README.md) |
| **Mealie** | `mealie` | `ghcr.io/mealie-recipes/mealie:v1.3.0` | `9000/TCP` | `mealie-k3s`, `mealie-talos` | `500Mi` (`/app/data`) | [Guide](apps/base/mealie/README.md) |
| **Wallabag** | `wallabag` | `docker.io/wallabag/wallabag:latest` | `7005/TCP` → `80` | `wallabag-k3s`, `wallabag-talos` | None configured | [Guide](apps/base/wallabag/README.md) |

See the [Applications Guide](apps/README.md) for conventions, Kustomize overlay structure, and onboarding steps.

---

## 📊 Monitoring Stack

Cluster observability is deployed in the `monitoring` namespace via Flux `HelmRelease` using **`kube-prometheus-stack`** (chart version `95.0` from `prometheus-community`):

- **Controllers**: [`monitoring/controllers/base/kube-prometheus-stack/`](monitoring/controllers/base/kube-prometheus-stack/) & [`monitoring/controllers/staging/`](monitoring/controllers/staging/)
- **Grafana Ingress**: [`monitoring/controllers/staging/kube-prometheus-stack/ingress.yaml`](monitoring/controllers/staging/kube-prometheus-stack/ingress.yaml) defines rules for `grafana-k3s.alanvarghese.dev` and `grafana-talos.alanvarghese.dev`.
- **Configs**: [`monitoring/configs/base/`](monitoring/configs/base/) & [`monitoring/configs/staging/`](monitoring/configs/staging/) *(reserved for custom dashboards, `PrometheusRule` alerts, and scrape configs)*
- **Features**: Automated CRD install/upgrade (`CreateReplace`) and drift detection enabled.

See the [Monitoring Guide](monitoring/README.md) for full details.

---

## 🔐 Secrets Management (SOPS + Age)

Secrets are stored encrypted in Git using **Mozilla SOPS** and **Age** public-key encryption:

- **SOPS Rules**: Configured in [`sops.yaml`](sops.yaml) to encrypt only `data` and `stringData` fields (`encrypted_regex: ^(data|stringData)$`) for `.yaml` files.
- **Flux Decryption**: The root `flux-system` Kustomizations, `apps` Kustomizations, and `infrastructure` networking Kustomizations configure `spec.decryption` with `provider: sops` and `secretRef: { name: sops-age }`.
- **Encrypted Secrets in Repo**:
  - [`apps/staging/homarr/homarr-secret.enc.yaml`](apps/staging/homarr/homarr-secret.enc.yaml) (`SECRET_ENCRYPTION_KEY`)
  - [`apps/staging/linkding/linkding-container-env-secret.yaml`](apps/staging/linkding/linkding-container-env-secret.yaml) (`LD_SUPERUSER_NAME`, `LD_SUPERUSER_PASSWORD`)
  - [`infrastructure/networking/cloudflared/k3s/cloudflare-secret.yaml`](infrastructure/networking/cloudflared/k3s/cloudflare-secret.yaml) (`tunnel-credentials` for `k3s-tunnel`)
  - [`infrastructure/networking/cloudflared/talos/cloudflare-secret.yaml`](infrastructure/networking/cloudflared/talos/cloudflare-secret.yaml) (`tunnel-credentials` for `talos-tunnel`)

> [!IMPORTANT]
> Local private keys (`age.agekey`), `.env`, and cluster kubeconfigs (`rancher-kubeconfig`, `devpod-kubeconfig`, `rancher-ca.crt`) are excluded via [`.gitignore`](.gitignore) and must **never** be committed to Git.

### Bootstrapping the `sops-age` Secret in a Cluster

```bash
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=./age.agekey
```

### Encrypting a Secret Locally

```bash
sops --config sops.yaml --encrypt --in-place path/to/secret.yaml
```

---

## 📁 Repository Structure

```text
.
├── .devcontainer/                             # Ubuntu 26.04 DevContainer with Mise & Docker socket mount
│   ├── devcontainer.json
│   └── Dockerfile
├── apps/                                      # Application workloads (Kustomize base + overlays)
│   ├── README.md
│   ├── base/
│   │   ├── Audio-bookshelf/                   # Audiobookshelf base manifests & README
│   │   ├── homarr/                            # Homarr base manifests & README
│   │   ├── linkding/                          # Linkding base manifests & README
│   │   ├── mealie/                            # Mealie base manifests & README
│   │   └── wallabag/                          # Wallabag base manifests & README
│   └── staging/                               # Staging overlays, Ingresses & SOPS-encrypted secrets
│       ├── Audio-bookshelf/
│       ├── homarr/
│       ├── linkding/
│       ├── mealie/
│       └── wallabag/
├── clusters/                                  # Flux CD v2 cluster roots
│   ├── README.md
│   ├── k3s/                                   # k3s cluster sync & Flux components
│   ├── talos/                                 # Talos Linux cluster sync & Flux components
│   └── rancher/                               # Reserved Rancher cluster directory
├── infrastructure/                            # Cluster infrastructure, controllers & networking
│   ├── README.md
│   ├── config/                                # Reserved cluster-wide configuration (base, k3s, talos)
│   ├── controllers/                           # HelmRepository & HelmRelease for Traefik
│   │   ├── base/traefik/
│   │   └── staging/traefik/
│   └── networking/
│       └── cloudflared/                       # Cloudflare Tunnel deployment & cluster overlays
│           ├── base/
│           ├── k3s/
│           └── talos/
├── monitoring/                                # Observability stack
│   ├── README.md
│   ├── configs/                               # Reserved for custom dashboards, alerts, and scrapes
│   │   ├── base/
│   │   └── staging/
│   └── controllers/                           # HelmRepository & HelmRelease for kube-prometheus-stack
│       ├── base/kube-prometheus-stack/
│       └── staging/
├── docs/                                      # Documentation index
│   └── README.md
├── mise.toml                                  # CLI toolchain specification
├── sops.yaml                                  # SOPS + Age encryption rules
└── README.md                                  # Main repository documentation (this file)
```

---

## 🚀 Quickstart & Tooling Setup

### 1. CLI Toolchain via Mise

[`mise.toml`](mise.toml) pins the full homelab CLI toolchain:
`age`, `cloudflared`, `docker-cli`, `flux2`, `github-cli`, `helm`, `k9s`, `kubectl`, `kubectx`, `kubens`, `python`, `sops`, `talosctl`, and `uv`.

```bash
# Install all tools defined in mise.toml
mise install
```

Or open the repository in a **DevContainer** ([`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json)), which ships Ubuntu 26.04 with `mise` pre-activated in `bash` and `zsh` and binds `/var/run/docker.sock`.

### 2. Verify Cluster & Flux Status

```bash
kubectl get nodes
flux get sources git
flux get kustomizations
flux get helmreleases -A
```

---

## 🌐 Accessing Services

### 1. Via Cloudflare Tunnel + Traefik Ingress

Application overlays configure `traefik` `Ingress` resources routed through Cloudflare Tunnel (`*.alanvarghese.dev`):

| Service | k3s URL | Talos URL |
| :--- | :--- | :--- |
| **Audiobookshelf** | `https://audio-k3s.alanvarghese.dev` | `https://audio-talos.alanvarghese.dev` |
| **Homarr** | `https://homarr-k3s.alanvarghese.dev` | `https://homarr-talos.alanvarghese.dev` |
| **Linkding** | `https://linkding-k3s.alanvarghese.dev` | `https://linkding-talos.alanvarghese.dev` |
| **Mealie** | `https://mealie-k3s.alanvarghese.dev` | `https://mealie-talos.alanvarghese.dev` |
| **Wallabag** | `https://wallabag-k3s.alanvarghese.dev` | `https://wallabag-talos.alanvarghese.dev` |
| **Grafana** *(manifest staged)* | `https://grafana-k3s.alanvarghese.dev` | `https://grafana-talos.alanvarghese.dev` |

### 2. Via Local Port-Forwarding

All application services expose `ClusterIP` endpoints and can also be accessed directly via `kubectl port-forward`:

```bash
# Audiobookshelf -> http://localhost:3005
kubectl port-forward -n audio-bookshelf svc/audio-bookshelf 3005:3005

# Homarr -> http://localhost:7575
kubectl port-forward -n homarr svc/homarr 7575:7575

# Linkding -> http://localhost:9090
kubectl port-forward -n linkding svc/linkding 9090:9090

# Mealie -> http://localhost:9000
kubectl port-forward -n mealie svc/mealie 9000:9000

# Wallabag -> http://localhost:7005
kubectl port-forward -n wallabag svc/wallabag 7005:7005

# Grafana (kube-prometheus-stack) -> http://localhost:3000
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

---

## 🛠 Day-2 Operations

```bash
# Inspect all Flux resources across namespaces
flux get all -A

# Force immediate Git fetch and reconciliation
flux reconcile source git flux-system
flux reconcile kustomization apps --with-source
flux reconcile kustomization monitoring-controllers --with-source

# Validate Kustomize manifests locally before pushing
kubectl kustomize apps/staging/homarr
kubectl kustomize infrastructure/networking/cloudflared/k3s
kubectl kustomize monitoring/controllers/staging

# Launch terminal UI for cluster inspection
k9s
```

---

## ➕ Adding New Applications

1. Create base manifests under `apps/base/<app-name>/` (`namespace.yaml`, `deployment.yaml`, `service.yaml`, optional `storage.yaml` / `configmap.yaml`, and `kustomization.yaml`).
2. Create an overlay under `apps/staging/<app-name>/kustomization.yaml` referencing `../../base/<app-name>/` (plus `ingress.yaml` and any environment ConfigMaps or SOPS-encrypted Secrets).
3. Validate rendering locally with `kubectl kustomize apps/staging/<app-name>`.
4. Commit and push to `main` — Flux CD reconciles `./apps/staging` every minute.

---

## 🗺 Roadmap

- [x] DevContainer + Mise reproducible CLI toolchain (`mise.toml`)
- [x] Multi-cluster Flux CD v2 GitOps roots (`clusters/k3s`, `clusters/talos`)
- [x] Deploy self-hosted apps (`Audio-bookshelf`, `homarr`, `linkding`, `mealie`, `wallabag`)
- [x] SOPS + Age encrypted secrets management (`sops.yaml`, `sops-age` Flux decryption)
- [x] Deploy `kube-prometheus-stack` monitoring via Flux HelmRelease
- [x] Expose workloads via Cloudflare Tunnels (`cloudflared`) and Traefik Ingresses
- [ ] Add custom Grafana dashboards and `PrometheusRule` alerts under `monitoring/configs/`
- [ ] Configure persistent volume backup/restore strategy
