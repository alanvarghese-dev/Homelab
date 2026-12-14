# 🔖 Linkding Application

[Linkding](https://github.com/sissbruecker/linkding) is a fast, minimalist, self-hosted bookmark manager designed to be clean, responsive, and easy to use.

---

## 📋 Overview & Specification

| Property | Value |
| :--- | :--- |
| **Namespace** | `linkding` |
| **Container Image** | `sissbruecker/linkding:1.31.0` |
| **Internal Port** | `9090` |
| **Service Type** | `ClusterIP` |
| **Ingress Hosts** | `linkding-k3s.alanvarghese.dev`, `linkding-talos.alanvarghese.dev` (`traefik`) |
| **Replicas** | `1` |
| **Persistent Storage** | `1Gi` (`linkding-data-pvc`) |
| **Data Mount Path** | `/etc/linkding/data` |
| **Run As User/Group** | `33:33` (`www-data`) |
| **Privilege Escalation** | `false` |

---

## 📁 Manifests Breakdown

### Base (`apps/base/linkding/`)
- **[`namespace.yaml`](namespace.yaml)**: Defines the dedicated `linkding` namespace for workload isolation.
- **[`deployment.yaml`](deployment.yaml)**: Defines the `linkding` Deployment:
  - Image: `sissbruecker/linkding:1.31.0`.
  - Exposes container port `9090`.
  - Loads environment variables from Secret `linkding-container-env` via `envFrom`.
  - Configures non-root security context (`runAsUser: 33`, `runAsGroup: 33`, `fsGroup: 33` for `www-data`).
  - Disallows privilege escalation (`allowPrivilegeEscalation: false`).
  - Mounts `linkding-data-pvc` at `/etc/linkding/data`.
- **[`service.yaml`](service.yaml)**: Internal `ClusterIP` service routing port `9090` to `app: linkding`.
- **[`storage.yaml`](storage.yaml)**: PersistentVolumeClaim `linkding-data-pvc` requesting `1Gi` (`ReadWriteOnce`).
- **[`kustomization.yaml`](kustomization.yaml)**: Groups the base manifests for Kustomize composition.

### Staging Overlay (`apps/staging/linkding/`)
- **[`kustomization.yaml`](../../staging/linkding/kustomization.yaml)**: References `../../base/linkding/` and includes the encrypted environment secret and Ingress.
- **[`linkding-container-env-secret.yaml`](../../staging/linkding/linkding-container-env-secret.yaml)**: SOPS/Age-encrypted `Secret` (`linkding-container-env`) supplying `LD_SUPERUSER_NAME` and `LD_SUPERUSER_PASSWORD` for automated superuser provisioning.
- **[`ingress.yaml`](../../staging/linkding/ingress.yaml)**: Configures Traefik `Ingress` routing `linkding-k3s.alanvarghese.dev` and `linkding-talos.alanvarghese.dev` to `linkding:9090`.

---

## 🚀 Access & Initial Setup

### 1. Via Ingress (Cloudflare Tunnel + Traefik)
- **k3s**: `https://linkding-k3s.alanvarghese.dev`
- **Talos**: `https://linkding-talos.alanvarghese.dev`

### 2. Via Port-Forward
You can also port-forward the `ClusterIP` service to your local machine:

```bash
kubectl port-forward -n linkding svc/linkding 9090:9090
```

Open **[http://localhost:9090](http://localhost:9090)** in your browser.

### 3. Superuser Credentials
Initial superuser credentials (`LD_SUPERUSER_NAME`, `LD_SUPERUSER_PASSWORD`) are automatically injected via the SOPS-encrypted `linkding-container-env` secret. If you need to create an additional superuser manually:

```bash
kubectl exec -it -n linkding deploy/linkding -- python manage.py createsuperuser
```

---

## 🧩 Browser Extension & Integrations

Linkding supports browser extensions for Chrome and Firefox as well as bookmarklets:
1. Log in to Linkding.
2. Go to **Settings > Integrations**.
3. Copy your API token to configure the Linkding browser extension.

---

## ⚠️ High Availability & Database Note

> [!NOTE]
> Linkding stores its data in an embedded **SQLite** database inside `/etc/linkding/data/db.sqlite3`.
>
> Because SQLite relies on local filesystem locks and the PVC uses `ReadWriteOnce`, the deployment runs with **`replicas: 1`** to prevent database lock contention.
>
> For horizontal scaling, configure an external PostgreSQL database (`LD_DB_ENGINE: postgres`, `LD_DB_HOST`, etc.).

---

## 🛠 Useful Commands

```bash
# Check pod status and logs
kubectl get pods -n linkding
kubectl logs -n linkding -l app=linkding -f

# Check storage binding, secret, and ingress
kubectl get pvc,secret,ingress -n linkding

# Restart Deployment
kubectl rollout restart deployment linkding -n linkding
```
