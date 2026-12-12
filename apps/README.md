# 📱 Applications Directory (`apps/`)

This directory houses all Kubernetes application workloads deployed to the homelab. Workload definitions follow the **Kustomize Base + Environment Overlay** pattern, continuously reconciled by **Flux CD** with **SOPS + Age** secret decryption.

---

## 🏗 Directory Architecture

```text
apps/
├── README.md                                  # This documentation guide
├── base/                                      # Reusable, environment-agnostic application definitions
│   ├── Audio-bookshelf/                       # Audiobookshelf server base
│   │   ├── configmap.yaml                     # Sets PORT=3005
│   │   ├── deployment.yaml                    # Deployment (1 replica, ghcr.io/advplyr/audiobookshelf:latest)
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml                     # 'audio-bookshelf' namespace
│   │   ├── service.yaml                       # ClusterIP service on port 3005
│   │   ├── storage.yaml                       # 3 × 1Gi PVCs (config, metadata, audiobooks)
│   │   └── README.md
│   ├── homarr/                                # Homarr dashboard base
│   │   ├── deployment.yaml                    # Deployment (1 replica, ghcr.io/homarr-labs/homarr:latest)
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml                     # 'homarr' namespace
│   │   ├── service.yaml                       # ClusterIP service on port 7575
│   │   ├── storage.yaml                       # 3 × 1Gi PVCs (config, database, icons)
│   │   └── README.md
│   ├── linkding/                              # Linkding bookmark manager base
│   │   ├── deployment.yaml                    # Deployment (1 replica, sissbruecker/linkding:1.31.0)
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml                     # 'linkding' namespace
│   │   ├── service.yaml                       # ClusterIP service on port 9090
│   │   ├── storage.yaml                       # 1Gi PVC (linkding-data-pvc)
│   │   └── README.md
│   ├── mealie/                                # Mealie recipe manager base
│   │   ├── deployment.yaml                    # Deployment (1 replica, ghcr.io/mealie-recipes/mealie:v1.3.0)
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml                     # 'mealie' namespace
│   │   ├── service.yaml                       # ClusterIP service on port 9000
│   │   ├── storage.yaml                       # 500Mi PVC (mealie-data-pvc)
│   │   └── README.md
│   └── wallabag/                              # Wallabag read-it-later base
│       ├── deployment.yaml                    # Deployment (1 replica, docker.io/wallabag/wallabag:latest)
│       ├── kustomization.yaml
│       ├── namespace.yaml                     # 'wallabag' namespace
│       ├── service.yaml                       # ClusterIP service on port 7005 -> 80
│       └── README.md
└── staging/                                   # Staging overlays applied by k3s and talos clusters
    ├── Audio-bookshelf/
    │   └── kustomization.yaml
    ├── homarr/
    │   ├── configmap.yaml                     # TZ, DEFAULT_COLOR_SCHEME, DISABLE_ANALYTICS
    │   ├── homarr-secret.enc.yaml             # SOPS-encrypted SECRET_ENCRYPTION_KEY
    │   └── kustomization.yaml
    ├── linkding/
    │   ├── kustomization.yaml
    │   └── linkding-container-env-secret.yaml # SOPS-encrypted LD_SUPERUSER_* env vars
    ├── mealie/
    │   └── kustomization.yaml
    └── wallabag/
        └── kustomization.yaml
```

---

## 📦 Application Catalog

| Application | Namespace | Base Path | Staging Path | Image | Replicas | Service Port | Persistent Storage |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **[Audiobookshelf](base/Audio-bookshelf/README.md)** | `audio-bookshelf` | `apps/base/Audio-bookshelf` | `apps/staging/Audio-bookshelf` | `ghcr.io/advplyr/audiobookshelf:latest` | `1` | `3005` | `3 × 1Gi` |
| **[Homarr](base/homarr/README.md)** | `homarr` | `apps/base/homarr` | `apps/staging/homarr` | `ghcr.io/homarr-labs/homarr:latest` | `1` | `7575` | `3 × 1Gi` |
| **[Linkding](base/linkding/README.md)** | `linkding` | `apps/base/linkding` | `apps/staging/linkding` | `sissbruecker/linkding:1.31.0` | `1` | `9090` | `1Gi` |
| **[Mealie](base/mealie/README.md)** | `mealie` | `apps/base/mealie` | `apps/staging/mealie` | `ghcr.io/mealie-recipes/mealie:v1.3.0` | `1` | `9000` | `500Mi` |
| **[Wallabag](base/wallabag/README.md)** | `wallabag` | `apps/base/wallabag` | `apps/staging/wallabag` | `docker.io/wallabag/wallabag:latest` | `1` | `7005` → `80` | None configured |

---

## 🔄 How Flux CD Reconciles Applications

Both [`clusters/k3s/apps.yaml`](../clusters/k3s/apps.yaml) and [`clusters/talos/apps.yaml`](../clusters/talos/apps.yaml) register a Flux `Kustomization` resource configured as follows:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  interval: 1m0s
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./apps/staging
  prune: true
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

### Subdirectory Discovery & Decryption
When Flux reconciles `./apps/staging`, `kustomize-controller` builds each overlay subdirectory containing a `kustomization.yaml`, decrypts any SOPS-encrypted secrets (`homarr-secret.enc.yaml`, `linkding-container-env-secret.yaml`) using the `sops-age` secret in `flux-system`, and applies/prunes the resulting manifests.

---

## 🚀 How to Add a New Application

### Step 1: Create Base Manifests
Create `apps/base/<app-name>/` with:
- `namespace.yaml`
- `deployment.yaml`
- `service.yaml`
- `storage.yaml` *(if persistent storage is needed)*
- `configmap.yaml` *(optional)*
- `kustomization.yaml`
- `README.md`

### Step 2: Create Staging Overlay
Create `apps/staging/<app-name>/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base/<app-name>/
```

If the application needs secrets, encrypt a Kubernetes `Secret` manifest with SOPS using [`sops.yaml`](../sops.yaml):

```bash
sops --config sops.yaml --encrypt --in-place apps/staging/<app-name>/<app>-secret.enc.yaml
```

### Step 3: Validate Locally
```bash
kubectl kustomize apps/staging/<app-name>
```

### Step 4: Commit and Push
Push to `main`. Flux reconciles `./apps/staging` every 1 minute.

---

## 🔒 Security & Sizing Conventions

1. **Dedicated Namespaces**: Every workload lives in its own namespace rather than `default`.
2. **Privilege Escalation Blocked**: Containers set `allowPrivilegeEscalation: false` and, where supported by the upstream image, run as non-root UID/GID (`33:33` or `1000:1000`).
3. **Storage & Replicas**: Single-replica deployments (`replicas: 1`) are paired with `ReadWriteOnce` PVCs (`500Mi`–`1Gi`) to avoid SQLite file-locking conflicts.
