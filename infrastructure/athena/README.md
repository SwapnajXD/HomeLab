# Athena infrastructure

## Shared observability and temporary project integration (December 13, 2026)

Athena is monitoring VM 102: LAN `10.10.10.10`, Tailscale `100.93.224.83`; existing allocation remains two vCPU/2048 MB/32 GB disk. Prometheus/Grafana/Loki remain centralized here. Existing Compose path `/home/ops/homelab/docker-compose/telemetry/docker-compose.yml`; service/container names are prometheus, grafana, loki, alloy, node-exporter, cadvisor, proxmox-exporter and glances.

Permanent telemetry services are shared HomeLab infrastructure. The 2026-12-13 operator verification confirms eleven project Prometheus alerts removed, remote-write receiver disabled and all eight shared scrape targets healthy. The original Prometheus data volume and guarded LAN endpoint were retained. Grafana's project dashboard remains for interview demonstrations, not as evidence of live project workloads. GitOps/DeployLab teardown is complete; this documentation update made no live change. See [verified project lifecycle](../../docs/project-validation.md).

At project acceptance, Prometheus had the remote-write receiver flag and LAN-only host bind; the dedicated nftables guard and Docker dependency restrict forwarded access. Existing image/volume/data and other targets were preserved. Rules were transferred/validated and reloaded; dashboard dev and prod import/save are recorded in acceptance. See [observability](../../docs/observability.md), [exact-known firewall details and gaps](../../docs/security.md), [configuration inventory](../../docs/configuration-exports.md), and [troubleshooting](../../docs/runbooks/observability-troubleshooting.md). Backup directory `/home/ops/gitops-observability-backup`, mode 0700, contains historical configuration copies; exact names except `gitops-alerts.before-prod.yml` remain unexported.

## Historical December 6 baseline and preserved configuration details

The snapshots/text below predate the remote-write, firewall and GitOps rule integration. Their old eight-target count and broader publish mapping are superseded by later acceptance observations, not evidence of current live configuration.

Athena VM 102 (Ubuntu Server 24.04.5 LTS) hosts the eight-container V2 observability stack. See [observability](../../docs/observability.md).

The previous Prometheus configuration and Promtail files are preserved in the [V1 telemetry archive](../../archive/v1/docker-compose/telemetry/) and [old Athena configs](../../archive/v1/configs/athena/). They do not establish the current V2 configuration.

The current Prometheus, Loki, Alloy and Compose snapshots are stored under [docker/telemetry](../../docker/telemetry/), matching the live project's relative path layout. The Proxmox exporter config contains a placeholder only; its credential was deliberately not stored. Exporter credentials must remain outside Git and the previously exposed credential should be rotated.

The authored Compose location is [docker/telemetry](../../docker/telemetry/); the checked-in copy is sanitized and is not a substitute for reviewing the live service before deployment.

On 2026-12-06, Apollo VM config output confirmed VM 102 at 2 vCPU / 2 GiB RAM / 32 GiB virtual disk. Its guest root LV was expanded online from 15 GiB to 30 GiB after disk exhaustion. The same day's post-repair backup job completed; restore has not been tested. The Prometheus `up` query returned eight series with value `1`, including `probes`.

Athena's Compose project is `telemetry`, with source path `/home/ops/homelab/docker-compose/telemetry/docker-compose.yml`. Runtime inspection identified these host config paths:

- `prometheus/prometheus.yml`, `prometheus/alert.rules.yml`, `prometheus/pve.yml`
- `loki/loki-config.yaml`
- `alloy/config.alloy`

Runtime inspection confirmed the project uses three persistent Docker volumes (`telemetry_prometheus_data`, `telemetry_grafana_data`, `telemetry_loki_data`). On 2026-12-06, the Prometheus volume was 3.72 GB and Athena root had 14 GB free before the root LV was expanded. The repository Compose config now specifies Prometheus 15-day/7-GB retention, persistent Alloy storage and per-service log rotation. These settings should be checked against the live Compose file before later changes. Loki config enables 168-hour retention and compaction. The supplied Compose/config exports passed local syntax checks; they are not a deployment test. The Proxmox exporter credential was exposed in supplied diagnostic output; rotate it and keep its replacement outside Git.
