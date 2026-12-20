# Shared Kubernetes and independent project authority

Hermes retains shared k3s, Argo CD and Traefik. Kubernetes GitOps/DeployLab temporary workloads and their project access/observer integration were retired December 13; empty project namespaces and historical dashboard remain. Implementation/acceptance completed, public showcase finalized at `79a10f8`; subsequent end-to-end redeployment is unverified.

Project Helm/Argo desired state, application CI, acceptance and future redeployment belong in the [canonical project sources](../docs/project-validation.md#maintainer-source-index), not a competing deployment tree here. Preserve persistent Floci/monitoring integrations accepted later when planning any future reuse of the shared cluster.

See [Kubernetes guide](../docs/kubernetes.md), [status](../docs/STATUS.md), [operations](../docs/operations.md) and [configuration inventory](../docs/configuration-exports.md). Olympus remains optional; no new workload deployment is claimed.
