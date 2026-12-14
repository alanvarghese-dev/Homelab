# 📚 Homelab Documentation (`docs/`)

Index of architectural guides, application documentation, and operational references for the homelab repository.

---

## 📑 Documentation Index

- **[Main Homelab Overview](../README.md)**: Architecture, clusters, infrastructure, apps catalog, monitoring, SOPS secrets, and quickstart.
- **[Clusters & GitOps Guide](../clusters/README.md)**: Flux CD v2 sync hierarchy for `k3s` and `talos`, SOPS bootstrap, and CLI operations.
- **[Infrastructure & Ingress Guide](../infrastructure/README.md)**: Cloudflare Tunnel (`cloudflared`), Traefik ingress controller, and cluster networking overlays.
- **[Monitoring Stack Guide](../monitoring/README.md)**: `kube-prometheus-stack` HelmRelease setup, Grafana Ingress, and configuration layout.
- **[Applications Guide](../apps/README.md)**: Kustomize base + staging overlay structure and application onboarding:
  - **[Audiobookshelf](../apps/base/Audio-bookshelf/README.md)** (`audio-bookshelf`)
  - **[Homarr](../apps/base/homarr/README.md)** (`homarr`)
  - **[Linkding](../apps/base/linkding/README.md)** (`linkding`)
  - **[Mealie](../apps/base/mealie/README.md)** (`mealie`)
  - **[Wallabag](../apps/base/wallabag/README.md)** (`wallabag`)

---

## 🔮 Planned Documentation

- [ ] Talos Linux node provisioning & `talosctl` upgrade runbook
- [ ] Persistent volume backup and disaster recovery strategy
- [ ] Custom Grafana dashboards and `PrometheusRule` alerting guidelines
- [ ] Cluster-wide infrastructure configuration (`infrastructure/config/`)
