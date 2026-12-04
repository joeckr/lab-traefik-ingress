# Testing & Validation

---

## 1. Local Container Smoke Test (`compose.yml`)

Validate Traefik startup, entrypoints, and healthcheck locally via Podman Compose:

```sh
mise run compose
curl -sf http://localhost:8080/ping
mise run logs
mise run down
```

---

## 2. Build Dependencies, Lint, Render & Scan

Before deploying to a cluster, download the upstream `traefik` dependency tarball and validate the chart:

```sh
# Build upstream traefik dependency
mise run helm-d
# or: helm dependency build deploy/helm/

# Lint the chart
mise run helm-l
# or: helm lint deploy/helm/

# Render templates to rendered.yaml
mise run helm-t
# or: helm template test deploy/helm/ > rendered.yaml

# Scan deploy/ with Trivy
mise run trivy-config

# Run all repository hook checks
mise run check
```

---

## 3. Deploying to the Kubernetes Cluster

Deploy the controller to your active cluster:

```sh
mise run helm-i
# or: helm install test deploy/helm/
```

---

## 4. Verifying Health & Controller Status

Verify that all controller pods run cleanly without restarts or Pod Security Admission rejections:

```sh
# Check pod status
kubectl get pods -l app.kubernetes.io/name=traefik

# Inspect pod events for any security policy rejections
kubectl describe pod -l app.kubernetes.io/name=traefik

# Stream controller logs
kubectl logs -l app.kubernetes.io/name=traefik -f

# Verify the LoadBalancer service and default IngressClass
kubectl get svc -l app.kubernetes.io/name=traefik
kubectl get ingressclass
```

---

## 5. Uninstalling from the Cluster

Clean up the deployed release:

```sh
mise run helm-u
# or: helm uninstall test
```
