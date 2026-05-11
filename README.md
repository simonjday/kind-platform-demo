# kind-platform-demo

Platform demo application for Kargo progressive delivery on kind cluster.

## Structure

- `kind-platform-demo/` — Helm chart with environment-specific values
  - `values-dev.yaml` — dev environment overrides
  - `values-staging.yaml` — staging environment overrides
  - `values-prod.yaml` — prod environment overrides
- `argocd/` — ArgoCD ApplicationSet for declarative deployments

## Deployment

Kargo automatically updates image tags in `values-dev.yaml`, `values-staging.yaml`, and `values-prod.yaml`.
ArgoCD watches this repository and syncs changes to the cluster.

## Environments

- **dev**: 1 replica, auto-promoted by Kargo
- **staging**: 2 replicas, manual promotion
- **prod**: 3 replicas, manual promotion

Kargo commits changes to this repo; ArgoCD applies them to the cluster.
