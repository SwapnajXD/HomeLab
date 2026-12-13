# Hermes Kubernetes source ownership

Hermes runs the accepted GitOps demo and DeployLab workloads. Their authoritative Helm chart, values, Argo Applications/AppProjects, observer RBAC and observability configuration live in `SwapnajXD/gitops-platform-config`; application CI lives in their application repositories. Avoid creating a competing desired state here.

See [Kubernetes and GitOps](../docs/kubernetes.md), [operations](../docs/operations.md), [observability](../docs/observability.md) and [source/dependency inventory](../docs/configuration-exports.md). Earlier empty directory scaffolding and host `~/k8s/` paths are historical layout records, not the active source of deployment authority. Olympus remains proposed; the accepted applications are already deployed.
