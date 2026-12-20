# Athena telemetry configuration snapshots

Sanitized December 6 Compose, Prometheus, Loki and Alloy snapshots record the shared Athena V2 baseline: Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. Existing project/volume identities and retention must be preserved; these files are not current complete deployable exports.

The snapshots specify Prometheus 15-day/7-GiB block retention, Loki 168-hour retention, persistent Alloy state and Docker JSON-log rotation. Current arguments/configuration and per-volume capacity require verification. Prometheus WAL/head is outside its block cap. Proxmox-exporter credentials and current Grafana datasource/database/routing state are not exported.

## Later lifecycle changes

December 13 GitOps retirement removed eleven project Prometheus alerts and disabled remote-write, retaining shared telemetry/data, guarded Prometheus access and the historical dashboard. Later AWS acceptance added the private native Hermes observer scrape, sanitized Alloy/Loki log integration, dedicated dashboard and eleven Grafana rules. December 17 Telegram delivery and December 20 persistent restricted Android Grafana access are dated accepted results, not current health checks.

The full current Compose/mount/argument map and effective private guard/monitoring configuration are not present here. Broader historical publish mappings are not current exposure guidance. Do not overwrite these snapshots or apply them blindly as a live recovery baseline. No snapshot was changed during the December 20 documentation reconciliation.

See [observability](../../docs/observability.md), [configuration inventory](../../docs/configuration-exports.md), [security](../../docs/security.md) and [recovery](../../docs/disaster-recovery.md). [Retired V1 Compose](../../archive/v1/docker-compose/telemetry/docker-compose.yml) remains historical.
