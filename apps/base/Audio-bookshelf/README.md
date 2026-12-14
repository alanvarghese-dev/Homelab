# 🎧 Audiobookshelf Application

[Audiobookshelf](https://www.audiobookshelf.org/) is a self-hosted audiobook and podcast server with mobile and web clients, progress syncing, and metadata management.

---

## 📋 Overview & Specification

| Property | Value |
| :--- | :--- |
| **Namespace** | `audio-bookshelf` |
| **Container Image** | `ghcr.io/advplyr/audiobookshelf:latest` |
| **Container / Service Port** | `3005` (`PORT: "3005"` via ConfigMap) |
| **Service Type** | `ClusterIP` |
| **Ingress Hosts** | `audio-k3s.alanvarghese.dev`, `audio-talos.alanvarghese.dev` (`traefik`) |
| **Replicas** | `1` |
| **Persistent Storage** | `3 × 1Gi` PVCs (`ReadWriteOnce`) |
| **Mount Paths** | `/config`, `/metadata`, `/audiobooks` |
| **Run As User/Group** | `1000:1000` |
| **Privilege Escalation** | `false` |

---

## 📁 Manifests Breakdown

### Base (`apps/base/Audio-bookshelf/`)
- **[`namespace.yaml`](namespace.yaml)**: Creates the dedicated `audio-bookshelf` namespace.
- **[`deployment.yaml`](deployment.yaml)**: Defines the `audio-bookshelf` Deployment:
  - Image: `ghcr.io/advplyr/audiobookshelf:latest`.
  - Loads environment variables from `audiobookshelf-configmap`.
  - Runs as `1000:1000` (`fsGroup: 1000`) with `allowPrivilegeEscalation: false`.
  - Mounts `audio-bookshelf-config`, `audio-bookshelf-metadata`, and `audio-bookshelf-audiobooks` PVCs.
- **[`service.yaml`](service.yaml)**: Internal `ClusterIP` service exposing port `3005`.
- **[`storage.yaml`](storage.yaml)**: Defines three `1Gi` `ReadWriteOnce` PVCs (`audio-bookshelf-config`, `audio-bookshelf-metadata`, `audio-bookshelf-audiobooks`).
- **[`kustomization.yaml`](kustomization.yaml)**: Aggregates the base manifests for Kustomize.

### Staging Overlay (`apps/staging/Audio-bookshelf/`)
- **[`kustomization.yaml`](../../staging/Audio-bookshelf/kustomization.yaml)**: References `../../base/Audio-bookshelf/` plus `configmap.yaml` and `ingress.yaml`.
- **[`configmap.yaml`](../../staging/Audio-bookshelf/configmap.yaml)**: Creates `audiobookshelf-configmap` setting `PORT: "3005"`.
- **[`ingress.yaml`](../../staging/Audio-bookshelf/ingress.yaml)**: Configures Traefik `Ingress` routing `audio-k3s.alanvarghese.dev` and `audio-talos.alanvarghese.dev` to `audio-bookshelf:3005`.

---

## 🚀 Access

### Via Ingress (Cloudflare Tunnel + Traefik)
- **k3s**: `https://audio-k3s.alanvarghese.dev`
- **Talos**: `https://audio-talos.alanvarghese.dev`

### Via Port-Forward
Port-forward the `audio-bookshelf` service to your local machine:

```bash
kubectl port-forward -n audio-bookshelf svc/audio-bookshelf 3005:3005
```

Open **[http://localhost:3005](http://localhost:3005)** in your browser to create the initial root user and configure libraries under `/audiobooks`.

---

## 🛠 Useful Commands

```bash
# Check pod status and logs
kubectl get pods -n audio-bookshelf
kubectl logs -n audio-bookshelf -l app=audio-bookshelf -f

# Check storage bindings and ingress
kubectl get pvc,ingress -n audio-bookshelf

# Restart Deployment
kubectl rollout restart deployment audio-bookshelf -n audio-bookshelf
```
