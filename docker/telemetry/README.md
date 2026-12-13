# Athena telemetry configuration snapshot

This directory contains sanitized Athena Compose, Prometheus, Loki and Alloy configuration snapshots supplied by the operator and updated for bounded storage behavior. It is not a complete deployable bundle: the Proxmox exporter credential is omitted, Grafana provisioning/database state is not exported, and image tags are mostly mutable `latest` tags.

Services: Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. The Compose file declares the Prometheus, Grafana, Loki and Alloy data volumes. The live project originally used persistent volumes named `telemetry_prometheus_data`, `telemetry_grafana_data` and `telemetry_loki_data`; preserve the Compose project identity and volume names when reconstructing data.

The current repository configuration specifies Prometheus 15-day time retention and a 7 GiB TSDB block-size cap, Loki 168-hour retention with compactor retention enabled, persistent Alloy state, and Docker JSON log rotation at 10 MiB × 3 files per service. Operator output reports Athena was updated after the disk incident; verify live arguments/config before relying on them. Prometheus size retention does not include WAL/head data.

Do not apply this snapshot blindly. Provision a replacement Proxmox exporter credential outside Git, review binds/ports and image versions, and validate the configuration first. The [retired V1 Compose](../../archive/v1/docker-compose/telemetry/docker-compose.yml) is not a current deployment source. See the [configuration status](../../docs/configuration-exports.md) and [observability guide](../../docs/observability.md).

## Later integration and snapshot age

The base telemetry services/volumes are shared infrastructure. Project rules, dashboards and application/Argo telemetry were temporary validation extensions; [GitOps/DeployLab teardown was verified complete on 2026-12-13](../../docs/project-validation.md): eleven project alerts removed, remote-write disabled, all eight shared targets healthy and original Prometheus volume preserved. Athena's guarded LAN endpoint and interview dashboard were retained. This update changed documentation only.

The checked-in Compose/config files are December 6 snapshots. They predate the LAN-only Prometheus bind, remote-write receiver flag and additional GitOps rule mounts. Those installed changes are documented in [observability](../../docs/observability.md) and [configuration inventory](../../docs/configuration-exports.md); the full current live export was inaccessible. Grafana dashboard source now exists in the GitOps config repository and dev/prod import/save was recorded; this is distinct from exporting Grafana DB/datasource state. Preserve these snapshots as dated records and do not deploy them as current configuration.
