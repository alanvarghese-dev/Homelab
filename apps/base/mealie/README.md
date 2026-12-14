# 🍲 Mealie Application

[Mealie](https://mealie.io/) is a self-hosted recipe manager and meal planner with a REST API and modern web interface. It lets you scrape recipes from URLs, plan weekly meals, and generate shopping lists.

---

## 📋 Overview & Specification

| Property | Value |
| :--- | :--- |
| **Namespace** | `mealie` |
| **Container Image** | `ghcr.io/mealie-recipes/mealie:v1.3.0` |
| **Internal Port** | `9000` |
| **Service Type** | `ClusterIP` |
| **Ingress Hosts** | `mealie-k3s.alanvarghese.dev`, `mealie-talos.alanvarghese.dev` (`traefik`) |
| **Replicas** | `1` |
| **Persistent Storage** | `500Mi` (`mealie-data-pvc`) |
| **Data Mount Path** | `/app/data` |
| **Run As User/Group** | `33:33` (`www-data`) |
| **Privilege Escalation** | `false` |

---

## 📁 Manifests Breakdown

### Base (`apps/base/mealie/`)
- **[`namespace.yaml`](namespace.yaml)**: Creates the isolated `mealie` namespace.
- **[`deployment.yaml`](deployment.yaml)**: Defines the `mealie` Deployment:
  - Image: `ghcr.io/mealie-recipes/mealie:v1.3.0`.
  - Exposes container port `9000`.
  - Enforces non-root security context (`runAsUser: 33`, `runAsGroup: 33`, `fsGroup: 33` for `www-data`).
  - Blocks privilege escalation (`allowPrivilegeEscalation: false`).
  - Mounts `mealie-data-pvc` to `/app/data`.
- **[`service.yaml`](service.yaml)**: Internal `ClusterIP` service routing port `9000` to `app: mealie`.
- **[`storage.yaml`](storage.yaml)**: PersistentVolumeClaim `mealie-data-pvc` requesting `500Mi` (`ReadWriteOnce`).
- **[`kustomization.yaml`](kustomization.yaml)**: Aggregates the base manifests into a reusable Kustomize package.

### Staging Overlay (`apps/staging/mealie/`)
- **[`kustomization.yaml`](../../staging/mealie/kustomization.yaml)**: References `../../base/mealie/` and includes `ingress.yaml`.
- **[`ingress.yaml`](../../staging/mealie/ingress.yaml)**: Configures Traefik `Ingress` routing `mealie-k3s.alanvarghese.dev` and `mealie-talos.alanvarghese.dev` to `mealie:9000`.

---

## 🚀 Access & Initial Setup

### 1. Via Ingress (Cloudflare Tunnel + Traefik)
- **k3s**: `https://mealie-k3s.alanvarghese.dev`
- **Talos**: `https://mealie-talos.alanvarghese.dev`

### 2. Via Port-Forward
Port-forward the `mealie` service to your local machine:

```bash
kubectl port-forward -n mealie svc/mealie 9000:9000
```

Open **[http://localhost:9000](http://localhost:9000)** in your browser.

### 3. Default Login Credentials
Mealie initializes with a default administrator account:

- **Email**: `changeme@example.com`
- **Password**: `MyPassword`

> [!CAUTION]
> **Change Credentials Immediately**: Navigate to **User Profile / Settings** right after logging in to update the email and password.

---

## ✨ Key Features

1. **Automatic Recipe Scraping**: Paste any recipe URL and Mealie extracts ingredients, instructions, and imagery via Schema.org metadata.
2. **Interactive Meal Planner**: Plan breakfast, lunch, and dinner on a weekly calendar.
3. **Smart Shopping Lists**: Add recipe ingredients directly to categorized grocery lists.
4. **Browser Bookmarklet**: Import recipes with one click.

---

## ⚠️ High Availability & Database Note

> [!NOTE]
> Mealie operates with an embedded **SQLite** database stored in `/app/data/mealie.db`.
>
> Because SQLite does not support concurrent writes across multiple processes and the PVC uses `ReadWriteOnce`, the deployment runs with **`replicas: 1`**.
>
> For horizontal scaling, configure an external PostgreSQL database (`DB_ENGINE: postgres`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_SERVER`, `POSTGRES_PORT`, `POSTGRES_DB`).

---

## 🛠 Useful Commands

```bash
# Check pod status and logs
kubectl get pods -n mealie
kubectl logs -n mealie -l app=mealie -f

# Check storage binding and ingress
kubectl get pvc,ingress -n mealie

# Restart Deployment
kubectl rollout restart deployment mealie -n mealie
```
