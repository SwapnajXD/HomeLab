# Observability

Athena VM 102 runs the telemetry stack. Hermes host and Docker metrics/logs feed it over the private VM bridge and Tailscale paths as configured. The observations below are dated operator output, not a live status guarantee.

## Components and data paths

| Component | Role | Current evidence |
|---|---|---|
| Prometheus | Scrapes Athena, Apollo, Hermes and external probe metrics | Query on 2026-12-06 returned eight `up` series, all value `1` |
| Grafana | Metrics and log UI | Container recovered after the disk repair; dashboards/data sources have not been independently checked/exported |
| Loki 3.0.0 | Log store | `/ready` returned HTTP 200; configured retention is 168 hours with compactor retention enabled |
| Alloy on Athena | Collects Athena Docker logs | Compose service; persistent application data not required for the reported log source |
| Alloy on Hermes | Collects Hermes Docker logs | Host systemd service with persistent state `/var/lib/alloy/data`; service active after bridge endpoint change |
| Node Exporter / cAdvisor | Host and Docker metrics | Athena and Hermes targets were up in the reported Prometheus query |
| Proxmox Exporter | Apollo metrics | Scrape target reported up; real credential is intentionally excluded and must be rotated/provisioned out of band |
| Glances | Host diagnostics | Athena service; Docker host networking |

The eight sampled Prometheus jobs were `cadvisor`, `hermes`, `hermes-cadvisor`, `node`, `probes`, `prometheus`, `proxmox`. The `up` query returned 1 for each. This is one sample, not proof of continuous availability.

Hermes Alloy pushes to Athena's private bridge endpoint `http://10.10.10.10:3100/loki/api/v1/push`. Hermes's systemd unit has `Restart=always` and an ordering drop-in after `tailscaled.service`. A query for `{host="hermes"}` returned 60 lines within the five-minute query window after the endpoint change. An older replayed Codexa line was rejected because it exceeded Loki's configured age window; it is separate from the 575 entries dropped during Athena's disk outage.

Hermes's Docker log pipeline does not collect K3s/containerd pod logs or the host journal. The K3s API and its metrics are separate gaps; host-level Node Exporter and cAdvisor do not establish Kubernetes-level observability.

## Data-flow diagrams

### Metrics

```mermaid
flowchart LR
    Sources["Apollo / Athena / Hermes exporters"] --> Prom["Prometheus on Athena<br/>8 up series observed Dec 6"]
    Prom --> Grafana["Grafana on Athena"]
```

### Logs

```mermaid
flowchart LR
    AthenaDocker["Athena Docker logs"] --> AlloyAthena["Alloy on Athena"]
    HermesDocker["Hermes Docker logs"] --> AlloyHermes["Alloy on Hermes<br/>persistent state"]
    AlloyAthena --> Loki["Loki on Athena<br/>168h retention"]
    AlloyHermes -->|Private bridge; recent logs queried| Loki
    Loki --> Grafana["Grafana Explore"]
    K3s["K3s/containerd logs"] -.->|Not collected| Loki
```

### Alert path

```mermaid
flowchart TB
    Prom["Prometheus"] --> Rule["InstanceDown rule"]
    Prom --> Grafana["Grafana"]
    Grafana -.-> Notify["Notification delivery not verified"]
    Disk["Disk alert / external heartbeat pending"] -.-> Notify
```

## Configuration and retention

Sanitized authored configuration is under [`docker/telemetry/`](../docker/telemetry/README.md). The operator supplied the compose and service configs; the repository snapshot includes post-incident bounded storage settings. On 2026-12-06 Athena's Prometheus data volume measured 3.72 GB before its root filesystem was expanded to 30 GiB.

- Prometheus: 15-day time retention and a 7 GiB TSDB block-size cap in the repository Compose config. The cap does not include WAL/head usage. The operator later deployed the config update; validate live arguments before treating these settings as a current host guarantee.
- Loki: 168-hour retention, old-sample rejection at 168 hours, compaction every 10 minutes and `retention_enabled: true` in the repository config.
- Docker logs: Compose services specify `json-file` rotation of 10 MiB per file and three files.
- Alloy Hermes: systemd storage path `/var/lib/alloy/data` is persistent. Athena's Compose draft includes a persistent Alloy volume.
- Grafana: database persists in its Docker volume; dashboards and data sources have not been exported to Git.

The Compose config passed the repository's documented validation previously, but current CI/local validation should be rerun after edits. Syntax validation is not a deployment or data-integrity test. Most image tags use `latest`, so deployments are not fully pinned/reproducible.

## Alerting and known gaps

The repository includes a Prometheus `InstanceDown` rule. Current firing, notification delivery, disk-space alerting and an external heartbeat have not been demonstrated. Historical Telegram configuration/success is not evidence of a current implementation. Keep the Proxmox exporter credential out of Git and rotate it because it was exposed in diagnostic output.

Follow-up priorities:

1. Add and verify an external heartbeat and Athena filesystem-space alert.
2. Export Grafana dashboards and datasource provisioning without secrets.
3. Add Kubernetes/containerd log and Kubernetes metric collection if required by the lab goals.
4. Pin image versions and verify effective running retention arguments.
5. Test alert firing, delivery and recovery, recording evidence.
