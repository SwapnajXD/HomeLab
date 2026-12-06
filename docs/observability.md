# V2 observability

Athena VM 102 is observability-only. The [post-migration report](history/athena-migration-report.md), incorporated 2026-10-09, records these eight services: Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances.

## Metrics and logs

The post-migration report verifies seven targets up and preservation of Prometheus, Grafana and Loki data. On 2026-12-06, after Athena's disk repair, a Prometheus `up` query returned eight series with value `1`, including the `probes` job. The table below is the last detailed target inventory (September 14); the new query did not re-export every scrape URL.

| Prometheus job | Reported target / instance | Status |
|---|---|---|
| cadvisor | `cadvisor:8080` | up |
| node | `node-exporter:9100` | up |
| probes | `probes-794f.onrender.com` | up |
| prometheus | `localhost:9090` | up |
| proxmox | `100.81.86.51` | up |
| hermes | `100.91.200.31:9100` | up |
| hermes-cadvisor | `100.91.200.31:8080` | up |

Proxmox Exporter exposes metrics on port 9221 and queries Apollo; Apollo's address is the monitored instance, not necessarily the scrape URL. Hestia is absent from active targets; historical series were retained. **Hermes host/Docker metrics integration is reported complete as of 2026-09-14** — Node Exporter and a dedicated cAdvisor (`0.60.5`, separate from Athena's `v0.49.1` instance recorded before migration) run directly on Hermes and are scraped by Athena's Prometheus over Tailscale. The Hermes cAdvisor was specifically upgraded from `v0.49.1` to `0.60.5` after the older version failed to expose Floci's container metrics (an `overlayfs` read-write-layer identification bug); the upgrade resolved it and Floci's `container_memory_usage_bytes` and related metrics are now confirmed flowing through.

```mermaid
flowchart LR
    %% Arrows show metric data flow, not connection initiation.
    Apollo["Apollo — Proxmox API<br/>100.81.86.51"] --> PVE["Proxmox Exporter on Athena<br/>Exporter port 9221"]
    Athena["Athena Linux host"] --> Node["Node Exporter<br/>node-exporter:9100"]
    Docker["Athena Docker containers"] --> Cadvisor["cAdvisor<br/>cadvisor:8080"]
    Probes["External probes<br/>probes-794f.onrender.com"]
    Prom["Prometheus on Athena<br/>Seven targets reported up after migration"]
    PVE -->|Scraped metrics| Prom
    Node -->|Scraped metrics| Prom
    Cadvisor -->|Scraped metrics| Prom
    Probes -->|Scraped metrics| Prom
    Prom -->|Self-scrape — localhost:9090| Prom
    Prom -->|Query results| Grafana["Grafana on Athena"]
    HermesNode["Node Exporter on Hermes<br/>100.91.200.31:9100"] -->|Scraped metrics| Prom
    HermesCadvisor["cAdvisor 0.60.5 on Hermes<br/>100.91.200.31:8080 — includes Floci"] -->|Scraped metrics| Prom
```

```mermaid
flowchart LR
    Docker["Athena — eight Docker containers<br/>JSON logs: 10m max-size / 3 files"]
    Socket["Docker socket<br/>Read-only mount"]
    Alloy["Grafana Alloy<br/>Labels: container / image / host"]
    Loki["Loki 3.0.0<br/>Seven-day retention / persistent volume"]
    Grafana["Grafana Explore"]
    Docker --> Socket --> Alloy
    Alloy -->|Push logs| Loki
    Loki -->|Query results| Grafana
    Evidence["Verification: fresh Grafana logs returned<br/>Complete container coverage not established"]
    Grafana --- Evidence
    HermesAlloy["Grafana Alloy on Hermes<br/>host=hermes"] -->|Push logs, incl. Floci| Loki
```

The September baseline records Alloy discovering containers using the mounted Docker socket and labeling logs with container, image and host. A Loki query for `{host="athena"}` returned fresh Grafana logs. This verifies that sample pipeline, not exhaustive per-container coverage. **Hermes's own Grafana Alloy instance** (installed as a systemd service, not a container, reading `unix:///var/run/docker.sock`) now pushes to replacement Athena Loki (`http://100.93.224.83:3100/loki/api/v1/push`) labeled `host="hermes"` — its Docker group membership (`usermod -aG docker alloy`) was needed for socket access, without weakening socket permissions or re-enabling Docker's TCP API. In the September 14 check, a `{host="hermes"}` query after restarting Floci returned 50 fresh log entries with correct `container`/`service_name` labels, confirming the Floci log path end-to-end.

## Configuration and retention

The details below are the September 12–14 configuration baseline. The migration preserved telemetry configuration, but no current export confirms every image tag, volume name or retention setting on VM 102.

Recorded Athena host stack directory: `~/homelab/docker-compose/telemetry/`. The repository destination is [docker/telemetry/](../docker/telemetry/); its current host export is pending. Reorganizing this repository did not relocate the running stack.

- Prometheus: `prometheus/prometheus.yml`; alert rule file mounted read-only at `/etc/prometheus/alert.rules.yml`. Validation passed with one rule file and one rule; readiness passed.
- Loki 3.0.0: `loki/loki-config.yaml`; retention `168h`, compaction interval `10m`, deletion delay `2h`, filesystem delete-request store. Configuration validation and readiness passed after startup stabilization.
- Grafana: host port 3001 → container 3000; version `13.0.1+security-01`, database health `ok`.
- cAdvisor: `v0.49.1`, healthy. Glances intentionally listens on port 61208 with host networking/PID mode.
- Docker JSON logs: `max-size=10m`, `max-file=3`, applied through container recreation.
- Journald: `SystemMaxUse=200M`, `RuntimeMaxUse=50M`, `MaxRetentionSec=7day`.

Persistent volumes: `telemetry_grafana_data`, `telemetry_loki_data`, `telemetry_prometheus_data`. Full configuration excerpts, image tags and validation commands are in rebuild sections 25–50.

## Next validation

Hermes host/Docker metrics and the Floci Docker log path are reported verified (see above). Host journal and K3s/containerd workload log collection remain unverified. Remaining: improve dashboards and alerting, integrate Hermes's own Kubernetes-level metrics/alert rules (currently only host + Docker-container level), and test a controlled Hermes failure while Athena remains available. Earlier Grafana/Telegram alerting records are historical; the supplied V2 health checks do not include a fresh notification-delivery test. All guests share Apollo, so host failure can interrupt both workloads and telemetry.

## Alerting validation

```mermaid
flowchart TB
    Prom["Prometheus on Athena"]
    Rules["Mounted alert.rules.yml<br/>One rule validated"]
    Prom -->|Evaluates locally| Rules
    subgraph Historical["Historical notification design — V2 delivery test pending"]
        Grafana["Grafana Alerting"]
        Contact["Notification policy / Telegram contact point"]
        Telegram["Telegram notification"]
        Grafana --> Contact --> Telegram
    end
    Prom -.->|Metric queries — revalidate alert configuration| Grafana
    Loki["Loki on Athena"] -.->|Log queries — revalidate alert configuration| Grafana
    Hermes["Hermes host/container metrics feed Prom<br/>Kubernetes-level alert rules still pending"] --> Prom
    Test["Pending: test firing, delivery and recovery notifications"]
    Telegram -.-> Test
    classDef pending fill:#fff3cd,stroke:#9a6700,color:#24292f;
    class Test,Grafana,Contact,Telegram pending;
```

## Post-migration verification and limits

The operator reports healthy Prometheus, Loki, Grafana and cAdvisor, seven scrape targets up, preserved telemetry data, and fresh Hermes Docker logs retrieved from Athena through Loki. Hermes Alloy uses `host="hermes"`; its HTTP interface is `100.91.200.31:12345`. The exact migration date is not supplied.

Image versions, retention values, volume names and the detailed 50-entry log check above are retained from the September baseline, not a new VM 102 configuration export. They require confirmation against the migrated stack. Grafana remains the detailed metrics/log interface; planned Olympus provides a lightweight overview. The report's general mention of Kubernetes dashboards does not establish collection of Kubernetes metrics or containerd logs.
