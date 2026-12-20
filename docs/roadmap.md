# Roadmap

HomeLab retains shared virtualization, networking, local backups, Kubernetes/Docker capacity and centralized observability. Latest closeout evidence is December 20, 2026; see [status](STATUS.md).

## Completed project scope

The Kubernetes GitOps Deployment Platform completed implementation/acceptance and retired temporary workloads December 13. Shared k3s/Argo CD/Traefik and monitoring, empty namespaces and historical dashboard remain; public showcase finalized at `79a10f8`. A subsequent end-to-end redeployment remains unverified.

The AWS Infrastructure & CI/CD Platform completed its agreed Floci scope, finalized at `27387d6`. Release transitions/rollback, zero-change convergence, guarded recovery, controlled restart and scoped ASG cleanup/redeployment were accepted; Release A, persistent Floci and monitoring retained. Real AWS remains deferred. Earlier drift and Nginx-only recovery are historical stages, not outstanding local implementation work.

Restricted Tailscale/mobile access and the persistent Android IPv4 Grafana exception were accepted by December 20. Do not list these as unfinished hardening or rerun acceptance during documentation maintenance.

## Open operational verification and reliability

- Present service/collector/rule health, effective dependencies and retained inventory need a future authorized review.
- Full VM/SQLite/host restoration, protected off-host backups, current integrity and measured disaster recovery remain unverified.
- Host cold boot/shutdown, dependency recovery, guest-agent runtime and actual backup schedule/retention behavior remain unverified.
- Apollo power/storage reliability remains unresolved in dated incidents.
- Sustained collector/spool/retention/storage/resource behavior, complete startup/terminal logs and genuine controller-event acceptance remain deferred.
- Historical catalog-maintenance outage exceeded its budget; later controlled restart acceptance does not remediate that result.
- Exact current sanitized configuration exports and mutable telemetry image disposition remain future maintenance work, not implementation authorized by this reconciliation.

## Optional deployments

[Olympus](olympus.md), D2Bus and future GitOps demonstrations require separate deployment decisions. Kube-state-metrics remains [deferred](kubernetes.md#deferred-kube-state-metrics); do not reopen scan gates here. GitOps NetworkPolicy was disabled; multi-node availability requires additional suitable infrastructure. Persistent application storage should be assessed only for workloads that need it.

Real AWS account/runtime/IAM/SSM/ECR/CloudWatch/state-locking/cost/cleanup acceptance, blue/green and automatic rollback remain separate deferred work. Public project references are in [project lifecycle](project-validation.md); private operational evidence remains excluded.
