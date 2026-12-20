# Evidence-supported project claims

Use dated evidence and distinguish permanent HomeLab operation from independent project implementation and application retention. [Status](STATUS.md) is authoritative; current health was not rechecked for this documentation.

- Operated a single-host Proxmox HomeLab separating Apollo virtualization/storage/networking/backups, Hermes Kubernetes/Docker capacity and Athena centralized observability.
- Completed the Kubernetes GitOps Deployment Platform with immutable image promotion, trusted configuration PR policy, Argo CD reconciliation and a controlled development rollback; temporary workloads retired December 13 while shared infrastructure and historical dashboard were retained. Public showcase finalized at `79a10f8`.
- Completed the AWS Infrastructure & CI/CD Platform's Floci scope with qualified Release A → B → A transitions, operator-authorized local CD, strict zero-change convergence and scoped application ASG cleanup/redeployment. Repository finalized at `27387d6`; real AWS deployment remains deferred and its repository is public.
- Adopted persistent Floci supervision with one lifecycle owner, Docker restart `no`, preserved container/data/read-only catalog and a controlled application recovery of **39.729 seconds against a 300-second budget**. This was not zero downtime or host disaster recovery.
- Added a private native Floci observer, sanitized persistent log pipeline, dedicated Grafana dashboard and eleven Grafana rules; operator confirmed Telegram firing/resolved delivery December 17. Do not extend this claim to all shared or retired GitOps alerts.
- Recorded approved Tailscale restrictions and accepted narrow persistent Android IPv4 Grafana access December 20, preserving broader monitoring restrictions without publishing private identities.
- Recovered Athena disk capacity and investigated Apollo reliability while preserving uncertainty and incident evidence.

Do not claim production AWS, production users, node-level HA, zero downtime, fully tested disaster recovery, off-host protection, cold-boot acceptance, automatic application rollback, complete controller/startup/terminal telemetry, sustained resource safety or security certification. Subsequent GitOps redeployment and current service health remain unverified. Earlier catalog maintenance exceeded its recovery budget; later measurements do not erase that limitation.

Detailed release/CI/acceptance evidence belongs in the [project source index](project-validation.md#maintainer-source-index). Keep private receipts, device/network identities, state metadata and recovery profiles outside public claims.
