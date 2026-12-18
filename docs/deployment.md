# Deployment Guide

This repository maintains [`deploy/helm/`](../deploy/helm/) as the Helm wrapper chart overriding the official upstream [`traefik`](oci://dhi.io/traefik-chart) chart (version `42.0.0`, Traefik `v3.7.14`) alongside a root [`compose.yml`](../compose.yml) for fast local Traefik experimentation.

---

## 1. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) to spin up Traefik (`dhi.io/traefik:3.8.3-debian13`) locally with Podman Compose without needing a Kubernetes cluster (exposes entrypoint `web` on `:8000` and dashboard/ping on `:8080`):

```sh
# Start Traefik in detached mode
mise run compose

# Follow logs
mise run logs

# Stop and remove container
mise run down
```

---

## 2. Chart Defaults & Overrides (`deploy/helm/values.yaml`)

[`deploy/helm/values.yaml`](../deploy/helm/values.yaml) configures the following hardened defaults on top of upstream `traefik`:

| Setting | Default in `deploy/helm/values.yaml` | Purpose |
|---|---|---|
| `traefik.deployment` | `enabled: true`, `kind: DaemonSet` | Deploys Traefik across cluster nodes for compact lab and bare-metal environments. |
| `traefik.podSecurityContext` | `runAsNonRoot: true`, UID/GID/`fsGroup: 65532`, `seccompProfile: RuntimeDefault` | Enforces non-root execution (`nonroot`) under PSS `restricted`. |
| `traefik.securityContext` | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: ["ALL"]` | Zero added Linux capabilities and immutable root filesystem (ephemeral `emptyDir` for `/tmp` and `/data`). |
| `traefik.service` | `enabled: true`, `single: true`, `type: LoadBalancer` | Maps external ports `80 -> 8000` and `443 -> 8443` without host networking or hostPort mappings. |
| `traefik.ingressClass` | `enabled: true`, `isDefaultClass: true` | Provisions and marks the `traefik` IngressClass as cluster default. |
| `traefik.providers.kubernetesCRD` | `enabled: true`, `allowCrossNamespace: false` | Enables Traefik CRDs (`IngressRoute`, `Middleware`, `TLSOption`) with namespace isolation. |
| `traefik.providers.kubernetesIngress` | `enabled: true`, `publishedService.enabled: true` | Enables standard Kubernetes Ingress (`networking.k8s.io/v1`) and syncs LoadBalancer status addresses. |
| `traefik.resources` | Requests `100m`/`90Mi`, Limits `500m`/`256Mi` | Predictable resource bounds for lab nodes. |
| `traefik.tolerations` | `control-plane` & `master` (`Exists`, `NoSchedule`) | Allows scheduling on tainted control-plane nodes. |

---

## 3. Deploying via Helm CLI (`mise`)

```sh
# 1. Build upstream traefik dependency, lint, and render manifests
mise run helm-d
mise run helm-l
mise run helm-t

# 2. Development / test release (`test` in current namespace)
mise run helm-i
# or: helm install test deploy/helm/

# Or install into a dedicated namespace (local chart or GHCR OCI)
helm upgrade --install ingress-traefik deploy/helm/ \
  --namespace traefik \
  --create-namespace

helm upgrade --install ingress-traefik oci://ghcr.io/joeckr/charts/ingress-traefik \
  --namespace traefik \
  --create-namespace

# 3. Uninstall
mise run helm-u
# or: helm uninstall ingress-traefik --namespace traefik
```

For GitOps deployments via Flux CD, see [GitOps (Flux CD)](gitops.md). For cluster verification steps, see [Testing & Validation](testing.md).
