# Roadmap

## Permanent infrastructure scope

HomeLab provides permanent virtualization, networking, backups, shared experimentation capacity and central observability for learning and testing. k3s and on-demand Floci are lab tools; independent application/project deployments are temporary consumers, not required permanent services.

## Temporary project lifecycle

**Kubernetes project teardown is pending.** Preserve the [project acceptance evidence and operational lessons](project-validation.md), and separately plan safe retirement of project workloads, Argo resources, access endpoints and telemetry attachments. Review installed host guards/service dependencies and shared consumers before removal. No teardown or live verification occurred in this documentation correction. Historical dev/prod acceptance and controlled rollback remain valid project outcomes without requiring indefinite deployment.

## Open reliability and operational work

- Establish protected off-host backups and independently verify archive integrity.
- Perform isolated VM/SQLite recovery and measure recovery behavior; no RPO/RTO guarantee yet.
- Address Apollo unclean-shutdown and SATA disk/cable concerns; keep incident baselines.
- Verify guest-agent runtime, actual retention and scheduler behavior; exported job is monthly, all guests, snapshot/zstd, no prune policy shown.
- For retained configuration, test firewall and Alloy startup after cold boot. If project observer renewal remains installed, its hardening/boot behavior remains a project lifecycle concern, not a reason to retain it permanently.
- Test alert firing, delivery and recovery; external heartbeat/disk-space alert work remains separate.
- Export remaining sanitized host configs, current Compose/rule mount map and datasource state; pin mutable telemetry image tags.
- If project NodePorts are retained while teardown is pending, their post-deployment unauthorized LAN rejection remains unverified; later cleanup must address their actual exposure.

## Deliberate deferred work

Within the independent Kubernetes project, kube-state-metrics and dependent replica/restart monitoring remain deferred with the [recorded decision](kubernetes.md#deferred-kube-state-metrics); do not repeat scans or reopen the gate during documentation maintenance. NetworkPolicy remains disabled pending an enforcement/connectivity decision. Multi-node HA needs another suitable node; replicas/PDBs on Hermes do not supply it. Persistent storage should be validated only for workloads that require it.

The proposed [Olympus dashboard](olympus.md) and D2Bus remain separate future work; temporary project applications were deployed at acceptance; teardown remains pending. The infra repository bootstraps Argo on existing k3s and does not provision the HomeLab/k3s. AWS platform source exists and Floci functional acceptance is recorded, but real AWS backend/IAM/compute/SSM/release/observability acceptance remains open. Strict emulator zero drift was not achieved.
