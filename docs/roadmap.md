# Roadmap

## Accepted platform scope

Apollo hosts Hermes and Athena. Hermes runs k3s/Argo CD with the GitOps demo and DeployLab in development/production; Athena provides central metrics/logs/dashboards. CI publishes immutable images, trusted promotion PRs feed Argo CD, and a controlled development rollback was demonstrated. Kubernetes application/Argo metrics and structured pod logs are integrated. Four application NodePorts have configured persistent guards and confirmed Tailscale browser access. See [acceptance evidence and limits](STATUS.md).

## Open reliability and operational work

- Establish protected off-host backups and independently verify archive integrity.
- Perform isolated VM/SQLite recovery and measure recovery behavior; no RPO/RTO guarantee yet.
- Address Apollo unclean-shutdown and SATA disk/cable concerns; keep incident baselines.
- Verify guest-agent runtime, actual retention and scheduler behavior; exported job is monthly, all guests, snapshot/zstd, no prune policy shown.
- Test firewall and Alloy/token-renewal behavior after cold boot; investigate renewal privilege boundaries.
- Test alert firing, delivery and recovery; external heartbeat/disk-space alert work remains separate.
- Export remaining sanitized host configs, current Compose/rule mount map and datasource state; pin mutable telemetry image tags.
- Verify post-deployment unauthorized LAN rejection with firewall counters.

## Deliberate deferred work

kube-state-metrics and dependent replica/restart monitoring remain deferred with the [recorded decision](kubernetes.md#deferred-kube-state-metrics); do not repeat scans or reopen the gate during documentation maintenance. NetworkPolicy remains disabled pending an enforcement/connectivity decision. Multi-node HA needs another suitable node; replicas/PDBs on Hermes do not supply it. Persistent storage should be validated only for workloads that require it.

The proposed [Olympus dashboard](olympus.md) and D2Bus remain separate future work; the first accepted platform applications are already deployed. The infra repository bootstraps Argo on existing k3s and does not provision the HomeLab/k3s. AWS platform source exists and Floci functional acceptance is recorded, but real AWS backend/IAM/compute/SSM/release/observability acceptance remains open. Strict emulator zero drift was not achieved.
