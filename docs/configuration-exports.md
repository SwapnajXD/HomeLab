# Configuration snapshots and reproducibility

This repository contains sanitized snapshots of important parts of the current environment. It is useful as reviewed documentation and a starting point for reconstruction, but is not a complete push-button deployment. Host-derived snapshots are dated and omit secrets and generated identifiers.

## Snapshot inventory

| Area | Repository material | State and remaining gap |
|---|---|---|
| Apollo guests/network | `infrastructure/apollo/vm-101.example.conf`, `vm-102.example.conf`, `interfaces`, firewall source and systemd unit/drop-in, backup job excerpt | Sanitized snapshots supplied 2026-12-06. Storage definitions and `interfaces.d` remain missing. Firewall script is stored as non-executable text. |
| Athena telemetry | `docker/telemetry/docker-compose.yml`, Prometheus config/rules, Loki config and Alloy config | Authored config snapshot; bounded retention, log rotation and persistent Alloy state are represented. Proxmox credential is omitted. Verify effective live settings before reuse. |
| Athena data | Compose volume names and observed sizes recorded in docs | Runtime data, Grafana DB, dashboards and datasource state are not in Git. |
| Hermes network/telemetry | `infrastructure/hermes/01-hermes.yaml`, Alloy config, unit snapshot and ordering drop-in example | Bridge Loki endpoint and `After=tailscaled.service` were confirmed in supplied live output. K3s config, Floci/cAdvisor/Node Exporter run definitions and `/etc/default/alloy` are missing. |
| Kubernetes | Workspace under `kubernetes/` | No persistent application manifests or workloads are present. Hermes K3s `config.yaml` has not been exported. |

## Validation and operational evidence

The Athena root logical volume was extended from 15 GiB to 30 GiB on 2026-12-06 after disk exhaustion. The supplied Compose snapshot was subsequently updated for Prometheus retention, bounded Docker logs and persistent Alloy state. The source configs are not secrets; the Proxmox exporter credential is excluded and must be provisioned out of band. Do not assume checked-in configs were applied unless dated host evidence confirms it.

Hermes Alloy uses persistent state `/var/lib/alloy/data`, is managed by systemd with `Restart=always`, and now sends to `http://10.10.10.10:3100/loki/api/v1/push`. The operator supplied `systemctl show` evidence for ordering after Tailscale and a Loki query returning 60 Hermes log lines in a recent five-minute window.

Local archive checks with `zstd -t` passed for seven backup archives, including the post-repair VM101 and VM102 archives. This checks compressed-stream integrity, not restore or boot behavior. The two post-repair backups are crash-consistent because guest filesystem freeze was skipped. No off-host copy or restore test is established.

## Reproduction work still needed

1. Export sanitized Apollo storage and remaining network files.
2. Export Grafana dashboards and datasource provisioning without secrets.
3. Export Hermes K3s settings and the authored run definitions for Floci and exporters.
4. Pin image tags and define secret injection separately from tracked config.
5. Validate the assembled stack in an isolated environment, then record differences from the live deployment.
6. Establish off-host backups and perform a restore test before claiming recoverability.

Do not reuse V1 archive examples as current config. Preserve Compose project name, volume identities, bind mounts and network names if a controlled deployment is later approved. A configuration syntax check does not justify applying it to a live host.
