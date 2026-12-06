# Operations guide

This guide distinguishes dated operator evidence from procedures that still need validation. It is not a substitute for checking the current host before a change.

## System ownership

| System | Role |
|---|---|
| Apollo | Proxmox VE, storage, VM networking/routing and local snapshots |
| Athena (VM 102) | Docker Compose observability stack |
| Hermes (VM 101) | Single-node K3s lab, on-demand Floci and host/Docker telemetry |
| Artemis | SSH, Git and remote Kubernetes administration |

VM 100 was deleted after the Athena migration. Hestia CT 101 is retired; current VM 101 is Hermes. Do not replay archive commands against current IDs.

## Current recorded state (2026-12-06)

- Athena root LV was expanded online to 30 GiB after disk exhaustion. Prometheus, Loki and Grafana were reported running for at least 24 minutes after recovery; a Prometheus query returned eight `up=1` series.
- Hermes Alloy is active, ordered after Tailscale and sends to Loki through Athena's private bridge. A recent query returned Hermes logs. Kubernetes/containerd logs are not collected.
- Apollo's reboot/power-delivery cause remains unknown. The NVMe unsafe-shutdown count and SATA backup-disk SMART attributes are concerning; see the [hardware incident](history/apollo-power-loss-2026-09.md).
- Local post-repair snapshot backups for VM101 and VM102 exist. Their compressed archives passed `zstd -t`; restore testing and off-host copies are not established.
- The scheduled monthly backup job was configured with `repeat-missed 0`; no Dec 1 scheduler entries were supplied. Do not infer why the run was absent.

## Safe operational sequence

Before changing infrastructure, identify the current guest ID and source config, check available storage, verify a recent recovery point, and preserve a console path. For monitoring changes, validate Compose and the service-specific configs, retain the existing telemetry volume names, and check service health and targets after a planned deployment. Keep credentials outside Git.

After a deployment, record the exact change, host/time, validation output and any rollback. For a recovery claim, record archive integrity separately from an actual isolated restore and service/data validation.

## Open operations work

1. Establish independent off-host backups; no restore drill is planned yet, so keep recovery claims limited to local archives and compression checks.
2. Address Apollo's repeated unclean shutdowns and SATA disk/cable concerns; do not keep the SATA disk as the sole backup copy.
3. Add external heartbeat and disk-space alerting; verify notification delivery.
4. Export Grafana dashboards/data sources and remaining host configuration.
5. Decide backup schedule/retention, verify guest-agent operation, and document the missed December run without assuming a cause.
6. Add Kubernetes/containerd metrics and logs only if required for the intended platform scope.

Historical procedures remain in [archived V1 runbooks](../archive/v1/documentation/runbook.md); check their dates and host IDs before applying any command.
