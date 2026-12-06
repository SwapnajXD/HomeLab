# Athena V2 telemetry

`docker-compose.yml`, Prometheus scrape/rule files, Loki config and Alloy config are sanitized snapshots of Athena's authored files supplied 2026-12-06. They preserve the reported Compose project layout and volume keys, but have not been validated against the host. The Proxmox exporter config is only a redacted example; the credential was omitted. Treat this Compose snapshot as non-deployable until a replacement credential is provisioned outside Git and the complete stack is reviewed.

The snapshot includes Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. Compose declares `prometheus_data`, `grafana_data` and `loki_data`, which runtime inspection identified as `telemetry_prometheus_data`, `telemetry_grafana_data` and `telemetry_loki_data`. No Alloy data volume is declared. Keep Proxmox credentials untracked.

Loki config sets a 168h sample rejection age and retention period with compactor retention enabled. Compose passes no explicit Prometheus time/size retention flags; record the effective runtime default before relying on a capacity estimate. Image tags use `latest` for most services. Before any deployment, review bind mounts, pin images where appropriate, validate Compose and service configs, and confirm existing telemetry volumes will be reused. The [old Compose snapshot](../../archive/v1/docker-compose/telemetry/docker-compose.yml) is historical and contains missing host-local dependencies.

[scripts/restart-telemetry.sh](../../scripts/restart-telemetry.sh) accepts an explicit Compose path. Do not run it with this snapshot until the omitted Proxmox credential is securely provisioned and the configuration is reviewed.
