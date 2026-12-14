# 📰 Wallabag Application

[Wallabag](https://wallabag.org/) is a self-hosted read-it-later application that saves web articles cleanly for offline and distraction-free reading.

---

## 📋 Overview & Specification

| Property | Value |
| :--- | :--- |
| **Namespace** | `wallabag` |
| **Container Image** | `docker.io/wallabag/wallabag:latest` |
| **Service Port** | `7005` → `80` (Container Port `7005`, Target Port `80`) |
| **Service Type** | `ClusterIP` |
| **Ingress Hosts** | `wallabag-k3s.alanvarghese.dev`, `wallabag-talos.alanvarghese.dev` (`traefik`) |
| **Replicas** | `1` |
| **Persistent Storage** | None configured in base manifests |
| **Privilege Escalation** | `false` |

---

## 📁 Manifests Breakdown

### Base (`apps/base/wallabag/`)
- **[`namespace.yaml`](namespace.yaml)**: Creates the dedicated `wallabag` namespace.
- **[`deployment.yaml`](deployment.yaml)**: Defines the `wallabag` Deployment:
  - Image: `docker.io/wallabag/wallabag:latest`.
  - Sets `allowPrivilegeEscalation: false` (pod security context uses `runAsUser: 0`, `runAsGroup: 0`, `fsGroup: 65534`).
- **[`service.yaml`](service.yaml)**: Internal `ClusterIP` service routing port `7005` to `targetPort: 80` on `app: wallabag`.
- **[`kustomization.yaml`](kustomization.yaml)**: Aggregates the base manifests for Kustomize.

### Staging Overlay (`apps/staging/wallabag/`)
- **[`kustomization.yaml`](../../staging/wallabag/kustomization.yaml)**: References `../../base/wallabag/` and includes `ingress.yaml`.
- **[`ingress.yaml`](../../staging/wallabag/ingress.yaml)**: Configures Traefik `Ingress` rules for `wallabag-k3s.alanvarghese.dev` and `wallabag-talos.alanvarghese.dev` on port `7005`.

> [!NOTE]
> In [`apps/staging/wallabag/ingress.yaml`](../../staging/wallabag/ingress.yaml), the `wallabag-talos.alanvarghese.dev` rule currently specifies backend service `linkding` instead of `wallabag`.

---

## 🚀 Access

### Via Ingress (Cloudflare Tunnel + Traefik)
- **k3s**: `https://wallabag-k3s.alanvarghese.dev`
- **Talos**: `https://wallabag-talos.alanvarghese.dev`

### Via Port-Forward
Port-forward the `wallabag` service to your local machine:

```bash
kubectl port-forward -n wallabag svc/wallabag 7005:7005
```

Open **[http://localhost:7005](http://localhost:7005)** in your browser.

> [!NOTE]
> Persistent storage (`storage.yaml`) is not yet attached in `apps/base/wallabag/`. Pod restarts or rescheduling will reset ephemeral container state until a PVC or external database is configured.

---

## 🛠 Useful Commands

```bash
# Check pod status and logs
kubectl get pods -n wallabag
kubectl logs -n wallabag -l app=wallabag -f

# Check ingress
kubectl get ingress -n wallabag

# Restart Deployment
kubectl rollout restart deployment wallabag -n wallabag
```
