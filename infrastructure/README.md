# 🌐 Infrastructure Directory (`infrastructure/`)

This directory manages cluster-level networking, ingress controllers, and shared infrastructure configuration across the homelab clusters using **Flux CD**, **Kustomize**, **Helm**, and **SOPS + Age**.

---

## 🏗 Directory Architecture

```text
infrastructure/
├── README.md                                  # This documentation guide
├── config/                                    # Reserved for cluster-wide infrastructure configs
│   ├── base/
│   ├── k3s/
│   └── talos/
├── controllers/                               # Infrastructure Helm controllers
│   ├── base/
│   │   └── traefik/
│   │       ├── kustomization.yaml             # Includes repository.yaml
│   │       ├── repository.yaml                # HelmRepository (https://traefik.github.io/charts)
│   │       └── release.yaml                   # HelmRelease traefik v43.3.0 (targetNamespace: traefik)
│   └── staging/
│       ├── kustomization.yaml                 # Targets traefik overlay
│       └── traefik/
│           └── kustomization.yaml             # References ../../base/traefik
└── networking/                                # Cluster networking & external connectivity
    └── cloudflared/
        ├── base/
        │   ├── kustomization.yaml             # Aggregates namespace.yaml and cloudflare.yaml
        │   ├── namespace.yaml                 # 'cloudflared' namespace
        │   └── cloudflare.yaml                # Deployment (2 replicas, cloudflare/cloudflared:latest)
        ├── k3s/
        │   ├── kustomization.yaml             # Base + k3s config.yaml + cloudflare-secret.yaml
        │   ├── config.yaml                    # ConfigMap configuring tunnel 'k3s-tunnel'
        │   └── cloudflare-secret.yaml         # SOPS-encrypted Secret 'tunnel-credentials'
        └── talos/
            ├── kustomization.yaml             # Base + talos config.yaml + cloudflare-secret.yaml
            ├── config.yaml                    # ConfigMap configuring tunnel 'talos-tunnel'
            └── cloudflare-secret.yaml         # SOPS-encrypted Secret 'tunnel-credentials'
```

---

## 🔄 Flux CD Reconciliation

Each cluster root reconciles the infrastructure layers it needs:

| Cluster | Flux Kustomization | Path | SOPS Decryption | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| **k3s** | `infrastucture-networking` | `./infrastructure/networking/cloudflared/k3s` | Yes (`sops-age`) | Deploys `cloudflared` (`k3s-tunnel`) using k3s's built-in Traefik |
| **Talos** | `infrastructure-controllers` | `./infrastructure/controllers/staging` | No | Deploys Traefik ingress controller |
| **Talos** | `infrastructure-networking` | `./infrastructure/networking/cloudflared/talos` | Yes (`sops-age`) | Deploys `cloudflared` (`talos-tunnel`) |

> [!NOTE]
> On Talos, [`clusters/talos/apps.yaml`](../clusters/talos/apps.yaml) declares `dependsOn: [infrastructure-controllers]` so ingress resources reconcile after the controller layer.

---

## ☁️ Cloudflare Tunnel (`networking/cloudflared/`)

Both `k3s` and `talos` overlays deploy [`cloudflared`](networking/cloudflared/base/cloudflare.yaml) into the `cloudflared` namespace:

- **Image**: `cloudflare/cloudflared:latest` (`replicas: 2`)
- **Tunnel Names**: `k3s-tunnel` (`k3s`) and `talos-tunnel` (`talos`)
- **Credentials**: Mounted from SOPS-encrypted `Secret/tunnel-credentials` at `/etc/cloudflared/creds/credentials.json`
- **Health & Metrics**: Exposed on `0.0.0.0:2000` with a liveness probe on `/ready`
- **Ingress Rules**:
  - `*.alanvarghese.dev` → `http://traefik.kube-system.svc.cluster.local:80`
  - `hello.example.com` → `hello_world` (connectivity test endpoint)
  - Catch-all → `http_status:404`

---

## 🚦 Traefik Ingress Controller (`controllers/`)

Defined under [`controllers/base/traefik/`](controllers/base/traefik/):

- **HelmRepository**: `traefik` (`https://traefik.github.io/charts`, `1h` sync interval) in `flux-system`
- **HelmRelease**: `traefik` chart version `43.3.0` (`30m` interval, `targetNamespace: traefik`, `createNamespace: true`)
  - Creates `IngressClass` `traefik` (`isDefaultClass: false`)
  - Enables `kubernetesIngress` provider
  - Exposes `ClusterIP` service on port `80` (`web` container port `8000`)

> [!NOTE]
> [`controllers/base/traefik/kustomization.yaml`](controllers/base/traefik/kustomization.yaml) currently lists `repository.yaml` only; add `release.yaml` to its `resources` list when ready to activate the `HelmRelease` deployment via Flux.

---

## 🛠 Useful Commands

```bash
# Check cloudflared pods and logs
kubectl get pods -n cloudflared
kubectl logs -n cloudflared -l app=cloudflared -f

# Check Traefik HelmRelease (Talos)
flux get helmreleases -n flux-system
kubectl get pods,svc -n traefik

# Validate Kustomize manifests locally
kubectl kustomize infrastructure/networking/cloudflared/k3s
kubectl kustomize infrastructure/networking/cloudflared/talos
kubectl kustomize infrastructure/controllers/staging
```
