# Roadmap

## Permanent infrastructure scope

HomeLab provides permanent virtualization, networking, backups, shared experimentation capacity and central observability for learning and testing. k3s and on-demand Floci are lab tools; independent application/project deployments are temporary consumers, not required permanent services.

## Temporary project lifecycle

**GitOps Platform and DeployLab teardown was verified complete on 2026-12-13.** Preserve the [acceptance evidence, operational lessons and teardown results](project-validation.md). Shared k3s/Argo CD/Traefik/Docker/Tailscale remain operational; empty project namespaces and the interview dashboard were retained. Floci remains installed but stopped, with AWS lifecycle separate. No cleanup or live check was executed by this documentation update.

## Open reliability and operational work

- Establish protected off-host backups and independently verify archive integrity.
- Perform isolated VM/SQLite recovery and measure recovery behavior; no RPO/RTO guarantee yet.
- Address Apollo unclean-shutdown and SATA disk/cable concerns; keep incident baselines.
- Verify guest-agent runtime, actual retention and scheduler behavior; exported job is monthly, all guests, snapshot/zstd, no prune policy shown.
- Test retained firewall and restored native Alloy startup after cold boot; project observer credentials and renewal timers were removed.
- Test alert firing, delivery and recovery; external heartbeat/disk-space alert work remains separate.
- Export remaining sanitized host configs, current Compose/rule mount map and datasource state; pin mutable telemetry image tags.
- Keep the completed project teardown record separate from future deployments; the four project NodePorts and Hermes project firewall rules were removed.

## Deliberate deferred work

Within the independent Kubernetes project, kube-state-metrics and dependent replica/restart monitoring remain deferred with the [recorded decision](kubernetes.md#deferred-kube-state-metrics); do not repeat scans or reopen the gate during documentation maintenance. NetworkPolicy remains disabled pending an enforcement/connectivity decision. Multi-node HA needs another suitable node; replicas/PDBs on Hermes do not supply it. Persistent storage should be validated only for workloads that require it.

The proposed [Olympus dashboard](olympus.md) and D2Bus remain separate future work; temporary project applications were deployed at acceptance and teardown was verified complete on 2026-12-13. The infra repository bootstraps Argo on existing k3s and does not provision the HomeLab/k3s. AWS platform source exists and Floci functional acceptance is recorded, but real AWS backend/IAM/compute/SSM/release/observability acceptance remains open. Strict emulator zero drift was not achieved.
