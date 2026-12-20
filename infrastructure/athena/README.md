# Athena infrastructure

Athena VM102 provides centralized Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. Recorded allocation remains Ubuntu 24.04.5, two vCPU, 2048 MB RAM and 32 GB virtual disk. No resource or host changes are inferred from project completion.

Latest closeout evidence is December 20, 2026. Preserve existing telemetry project identity, data volumes, retention, internal datasources and shared collection. Current service/target counts, capacity and alert states were not checked here.

## Retained integrations and access

The December 13 GitOps retirement removed eleven project Prometheus alerts and disabled remote-write while preserving the guarded endpoint/data volume and historical dashboard. Later Floci integration adds a private Hermes-observer scrape, sanitized logs through existing Alloy/Loki, a dedicated Grafana dashboard and eleven Grafana-managed rules. December 17 Telegram firing/resolved delivery was operator-confirmed; this is historical scoped acceptance.

Athena retains the independent Prometheus guard and persistent monitoring access guard. Approved Android Grafana access was accepted December 20 through a narrow persistent Tailscale IPv4 exception covering host and original-destination-checked Docker-forwarded paths. It does not extend Loki/Alloy access or broader operator/log source sets. Boot behavior/current enforcement remain unverified; private identities/allowlists/renders stay outside public docs.

## Snapshot and recovery limits

The [telemetry snapshots](../../docker/telemetry/README.md) are dated December 6 and not a complete current deployable bundle. Current Compose/mount/argument map, datasource/routing exports and host guard details require private inventory. Generic service/container names in the snapshot match its recorded eight-service baseline, not proof of current service count.

The guest root LV was expanded after disk exhaustion; prior capacity samples are historical. Preserve [disk incident](../../docs/history/athena-disk-full-2026-12.md) and [migration history](../../docs/history/athena-migration-report.md). Current free space and full restoration remain unverified. The historical Proxmox-exporter credential issue requires private status verification; credentials are not stored in the sanitized example.

See [status](../../docs/STATUS.md), [observability](../../docs/observability.md), [security](../../docs/security.md), [configuration inventory](../../docs/configuration-exports.md) and [recovery](../../docs/disaster-recovery.md).
