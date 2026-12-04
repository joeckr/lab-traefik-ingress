# Documentation

Detailed documentation for `lab-traefik-ingress` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Guide](deployment.md) — Local Traefik Compose (`compose.yml`), chart defaults & overrides (`deploy/helm/values.yaml`), Helm CLI installation, and uninstallation.
- [GitOps (Flux CD)](gitops.md) — Reconciling the published GHCR OCI chart (`oci://ghcr.io/joeckr/charts/ingress-traefik`) via Flux CD.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) architecture, zero-capability unprivileged ports, read-only root filesystem, and compliance matrix.
- [Testing & Validation](testing.md) — Local Compose testing, chart dependency building, linting, rendering, Trivy config scanning, and live cluster verification.
