# 🧭 Homarr Application

[Homarr](https://homarr.dev/) is a customizable, modern self-hosted dashboard for organizing homelab services, bookmarks, and integrations.

---

## 📋 Overview & Specification

| Property | Value |
| :--- | :--- |
| **Namespace** | `homarr` |
| **Container Image** | `ghcr.io/homarr-labs/homarr:latest` |
| **Internal Port** | `7575` |
| **Service Type** | `ClusterIP` |
| **Ingress Hosts** | `homarr-k3s.alanvarghese.dev`, `homarr-talos.alanvarghese.dev` (`traefik`) |
| **Replicas** | `1` |
| **Persistent Storage** | `3 × 1Gi` PVCs (`ReadWriteOnce`) |
| **Mount Paths** | `/app/data/configs`, `/app/database`, `/app/public/icons` |
| **Privilege Escalation** | `false` |

---

## 📁 Manifests Breakdown

### Base (`apps/base/homarr/`)
- **[`namespace.yaml`](namespace.yaml)**: Creates the dedicated `homarr` namespace.
- **[`deployment.yaml`](deployment.yaml)**: Defines the `homarr` Deployment:
  - Image: `ghcr.io/homarr-labs/homarr:latest`.
  - Exposes container port `7575`.
  - Loads environment variables from `homarr-configmap` and `homarr-secret` via `envFrom`.
  - Sets `allowPrivilegeEscalation: false`.
  - Mounts `homarr-config`, `homarr-database`, and `homarr-icons` PVCs.
- **[`service.yaml`](service.yaml)**: Internal `ClusterIP` service exposing port `7575`.
- **[`storage.yaml`](storage.yaml)**: Defines three `1Gi` `ReadWriteOnce` PVCs (`homarr-config`, `homarr-database`, `homarr-icons`).
- **[`kustomization.yaml`](kustomization.yaml)**: Aggregates the base manifests for Kustomize.

### Staging Overlay (`apps/staging/homarr/`)
- **[`kustomization.yaml`](../../staging/homarr/kustomization.yaml)**: References `../../base/homarr/` and includes the staging ConfigMap, encrypted Secret, and Ingress.
- **[`configmap.yaml`](../../staging/homarr/configmap.yaml)**: Sets `TZ: "Asia/Kolkata"`, `DEFAULT_COLOR_SCHEME: "dark"`, and `DISABLE_ANALYTICS: "true"`.
- **[`homarr-secret.enc.yaml`](../../staging/homarr/homarr-secret.enc.yaml)**: SOPS/Age-encrypted `Secret` (`homarr-secret`) supplying `SECRET_ENCRYPTION_KEY`.
- **[`ingress.yaml`](../../staging/homarr/ingress.yaml)**: Configures Traefik `Ingress` routing `homarr-k3s.alanvarghese.dev` and `homarr-talos.alanvarghese.dev` to `homarr:7575`.

---

## 🚀 Access

### Via Ingress (Cloudflare Tunnel + Traefik)
- **k3s**: `https://homarr-k3s.alanvarghese.dev`
- **Talos**: `https://homarr-talos.alanvarghese.dev`

### Via Port-Forward
Port-forward the `homarr` service to your local machine:

```bash
kubectl port-forward -n homarr svc/homarr 7575:7575
```

Open **[http://localhost:7575](http://localhost:7575)** in your browser.

---

## 🛠 Useful Commands

```bash
# Check pod status and logs
kubectl get pods -n homarr
kubectl logs -n homarr -l app=homarr -f

# Check storage bindings, secrets, and ingress
kubectl get pvc,secret,ingress -n homarr

# Restart Deployment
kubectl rollout restart deployment homarr -n homarr
```
