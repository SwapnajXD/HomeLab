# Shared Hermes Kubernetes and retired project workloads

Hermes retains single-node k3s, Argo CD, Traefik and existing cluster components as shared HomeLab infrastructure. Recorded k3s version is `v1.36.4+k3s1`; version/current readiness were not rechecked. Recorded datastore is SQLite, not embedded etcd. Preserve a consistent datastore, token and server configuration privately; see [recovery](disaster-recovery.md).

## Completed implementation and retirement

The Kubernetes GitOps Deployment Platform completed scoped implementation/acceptance: immutable image publication/promotion, trusted configuration PR policy, Argo dev/prod reconciliation, application health/release metadata, metrics/logs and controlled Git rollback. This is historical project acceptance, not a permanent application inventory.

Temporary workloads were retired **December 13, 2026**. Root/five child Applications, three project AppProjects, six workload pods, four application NodePorts, dedicated observer RBAC/credentials/renewal, project host access rules and eleven GitOps Prometheus alerts were removed. Remote-write was disabled. Shared k3s, Argo CD, Traefik, Docker/Tailscale and central monitoring remained. Empty project namespaces and historical Grafana dashboard were retained.

Current checks must target the shared node/system components and intended owners, not require removed Applications, workload replica counts, NodePorts or renewal timers. Do not reinstate old unit dependencies or use stale endpoint checks as permanent recovery criteria.

## Future redeployment and source authority

Public showcase finalized at `79a10f8`; [project overview](https://github.com/SwapnajXD/gitops-deploy-platform). Exact release identities, manifests, AppProject/RBAC controls, CI policy, quota/rollout details and acceptance remain in the project repositories rather than being duplicated here. The infra project bootstraps Argo CD on pre-existing k3s; it does not provision HomeLab VMs or k3s.

Authorized maintainers should use the [canonical teardown/redeployment guide](https://github.com/SwapnajXD/gitops-platform-config/blob/main/docs/teardown-redeployment.md). Its original stopped-Floci and shared-target observations predate later AWS persistence/monitoring acceptance: future redeployment must preserve those later integrations and use current inventory. Reuse the historical dashboard deliberately rather than creating duplicates.

A subsequent end-to-end redeployment and clean-room installation remain unverified. Reusing source/images is not replaying old acceptance, a reason to restore obsolete credentials, or authorization to expose old ports.

## Deferred kube-state-metrics

Kube-state-metrics and dependent restart/replica monitoring remain deferred. Earlier signature/vulnerability/provenance investigations did not establish an installed KSM integration. Do not reopen scans, deploy KSM or upgrade Kubernetes solely for documentation maintenance. GitOps NetworkPolicy was disabled; single-node replicas/PDBs do not supply node-level HA or a zero-downtime guarantee.

## Floci boundary

Persistent Floci is a Docker runtime separate from Kubernetes. Its observer/monitoring integration and retained dev application belong to the AWS project, not the retired Kubernetes deployment. See [Floci](services/floci.md), [project lifecycle](project-validation.md) and [canonical status](STATUS.md). Full VM/SQLite recovery, cold boot and present service health remain unverified.
