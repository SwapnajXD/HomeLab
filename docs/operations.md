# Operations guide

Apollo owns virtualization/storage/networking/backups; Hermes owns shared Kubernetes/Docker services, persistent supervised Floci, native Alloy and the Floci observer; Athena owns centralized observability. See [inventory](infrastructure.md) and [dated status](STATUS.md). No operational commands were executed for this documentation synchronization.

## Retained service checks for a future authorized review

| Host / component | Read-only evidence to collect | Interpretation |
|---|---|---|
| Apollo | Guest inventory, storage/backup-job results, current archives and host reliability | VM101 is Hermes QEMU, not historical Hestia LXC; archive existence is not restore acceptance |
| Hermes shared platform | Effective k3s/Argo/Traefik/Docker/Tailscale units, node/system pods, intended Applications and storage | Removed project apps/NodePorts/observer identity are not expected services |
| Hermes Floci | Supervisor active/enabled state, private guard check, same container identity/restart policy, data/catalog/network preservation | Docker restart remains `no`; container running alone is not application readiness |
| Hermes observer/Alloy | Collector freshness, merged pipelines, spool/cursors/positions, current unit/drop-ins and guarded endpoint | Preserve shared Docker logging; event telemetry and complete logs have scoped limits |
| Athena | Existing telemetry containers/volumes/datasources, fresh samples/logs, actual rules/routing and guard loaders | No fixed historical target count or current rule state assumed; remote-write disabled |
| Approved clients | Existing authorized management/Grafana paths and policy/host-rule ownership | Do not repeat accepted mobile/access tests merely for documentation; present enforcement is unverified here |

Collect selected metadata only, not raw container environment, kubeconfig/token contents, private profiles, full logs or secrets. Keep operational evidence private. Existing healthcheck output cannot identify missing expected services, prove application readiness or establish whole-lab health.

## Floci maintenance and restart ownership

Use only the accepted supervisor and canonical AWS runbook for future authorized lifecycle work. Establish fresh exclusive maintenance ownership; preserve existing container/data/catalog and unrelated resources. Maintenance stop, resume and detach are different controls. Do not use Docker/Compose restart/recreation, replay an archived lease or run old recovery kits as ordinary operations.

The historical controlled restart recovered the application in 39.729 seconds against 300 seconds. Host boot/shutdown, application-crash recovery and dependency recovery remain unverified. See [Floci](services/floci.md) and [backup/recovery](disaster-recovery.md).

## Retired Kubernetes workload checks

GitOps project workloads, Applications/AppProjects, four NodePorts, observer credentials/renewal and project alerts were retired December 13. Their old endpoint and quota/replica checks are historical, not routine shared-platform checks. Shared Argo CD and the historical dashboard remain; do not bootstrap the old root or hard-refresh nonexistent project Applications to satisfy this guide.

A future deployment is a new authorized session. Use the canonical [teardown/redeployment documentation](project-validation.md#maintainer-source-index), current source/ownership review and capacity inventory. It must preserve the persistent Floci/monitoring integration accepted after the original GitOps runbook baseline; do not replay its old stopped-Floci assumption. Subsequent end-to-end redeployment remains unverified.

## Further procedures

- [Observability troubleshooting](runbooks/observability-troubleshooting.md): shared services and retained Floci collection.
- [Firewall recovery](runbooks/firewall-recovery.md): dedicated guards and the accepted mobile exception.
- [Disaster recovery](disaster-recovery.md): VM/SQLite boundaries and supervisor-aware maintenance.
- [Configuration inventory](configuration-exports.md): known references and missing exact exports.

No service restart, firewall change, deployment, Terraform operation or acceptance rerun is part of this documentation task.
