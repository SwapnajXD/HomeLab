# Athena infrastructure

Athena VM 102 (Ubuntu Server 24.04.5 LTS) hosts the eight-container V2 observability stack. See [observability](../../docs/observability.md).

The previous Prometheus configuration and Promtail files are preserved in the [V1 telemetry archive](../../archive/v1/docker-compose/telemetry/) and [old Athena configs](../../archive/v1/configs/athena/). They do not establish the current V2 configuration.

The current Prometheus, Loki, Alloy and Compose snapshots are stored under [docker/telemetry](../../docker/telemetry/), matching the live project's relative path layout. The local Prometheus alert rule is a prior reference copy; the supplied live rule has been copied alongside the snapshot. The Proxmox exporter config contains a placeholder only; its credential was deliberately not stored. Exporter credentials must remain outside Git.

The intended Compose location is [docker/telemetry](../../docker/telemetry/).

On 2026-12-06, Apollo VM config output confirmed VM 102 at 2 vCPU / 2 GiB RAM / 32 GiB virtual disk. Its guest root LV was expanded online from 15 GiB to 30 GiB after disk exhaustion. The same day's post-repair backup job completed; restore has not been tested. The Prometheus `up` query returned eight series with value `1`, including `probes`.

Athena's Compose project is `telemetry`, with source path `/home/ops/homelab/docker-compose/telemetry/docker-compose.yml`. Runtime inspection identified these host config paths:

- `prometheus/prometheus.yml`, `prometheus/alert.rules.yml`, `prometheus/pve.yml`
- `loki/loki-config.yaml`
- `alloy/config.alloy`

Runtime inspection confirmed the project uses three persistent Docker volumes (`telemetry_prometheus_data`, `telemetry_loki_data`, `telemetry_grafana_data`). Compose declares no Alloy data volume. Prometheus Compose args contain no explicit retention flags; Loki config enables 168h retention and compaction. These are source snapshots, not validated deployment files. The Proxmox exporter password appeared in the supplied output; treat it as exposed and rotate it before continuing to rely on that credential.
