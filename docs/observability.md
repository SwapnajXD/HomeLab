# Centralized observability

Athena VM102 provides permanent shared Prometheus, Grafana and Loki infrastructure; native Hermes Alloy and existing exporters provide host/Docker telemetry. Operator verification on 2026-12-13 confirms GitOps Platform and DeployLab teardown complete: original native Alloy Docker logging restored, eleven project Prometheus alerts removed, remote-write receiver disabled, and all eight shared scrape targets healthy. The original Prometheus data volume and Athena guarded LAN endpoint were preserved. The project Grafana dashboard remains for interview demonstrations; its panels do not imply active project workloads or fresh samples. Detailed integration below is historical acceptance evidence. See [verified teardown](project-validation.md).

## Existing Athena services

The inspected local Compose snapshot corresponds to `/home/ops/homelab/docker-compose/telemetry/docker-compose.yml`. All service and container names match: `prometheus`, `grafana`, `loki`, `alloy`, `node-exporter`, `cadvisor`, `proxmox-exporter`, `glances`. This preserves existing exporters and Docker logging. Loki image is `grafana/loki:3.0.0`; Prometheus was `prom/prometheus:latest`, and most other tags are mutable. See the [snapshot caveat](../docker/telemetry/README.md): the December 6 file predates remote-write changes and new rule mounts; it is not a current deployable export.

Existing data volumes: `telemetry_prometheus_data`, `telemetry_grafana_data`, `telemetry_loki_data`; the local snapshot also declares persistent Alloy data. Preserve project identity `telemetry`, volume names/data and existing targets. Prometheus retention is 15 days/7 GB (block retention excludes WAL/head usage). Loki retains its configured 168-hour window and compaction; no Loki retention change was made for this integration. Docker JSON logs have 10 MiB × 3 rotation in the snapshot.

Network `telemetry_telemetry-net`: observed subnet `172.18.0.0/16`, bridge `br-750e7271fbc0` (can change on recreation). Grafana access `http://100.93.224.83:3001`; Prometheus datasource `http://prometheus:9090`; Loki stays on existing infrastructure.

## Shared metrics path

```mermaid
flowchart LR
    Exporters["Apollo / Athena / Hermes host and Docker exporters"] --> Prom["Shared Athena Prometheus<br/>eight shared targets healthy"]
    Prom --> Grafana["Shared Grafana"]
```

### Temporary project metric collection — acceptance record

The diagram above shows shared infrastructure telemetry only. The separate [project topology](project-validation.md#project-validation-topology--historical-acceptance) records temporary application/Argo scraping and LAN remote-write.

The demo and Argo metric discovery originally built `.svc` DNS addresses. Native host Alloy could not resolve cluster-internal DNS, so config commit `e8e45ebe5245d714d13533da40ba9ca5d066953c` changed scrape addresses to discovered `__meta_kubernetes_service_cluster_ip` and service port. It supports IPv4/IPv6 formatting, rejects headless/invalid addresses, and preserves the intended original instance label. Native validation and live reload succeeded; all affected targets subsequently reported `up=1`.

DeployLab uses pod discovery in `gitops-dev`/`gitops-prod`, requiring the named `http` container port 3000, constructing IPv4/IPv6 pod-IP scrape addresses. Job `deploylab_pods`, path `/metrics`, interval 30s; labels include namespace, pod, environment, `service=deploylab`, `cluster=hermes`, instance. Each production replica is observed independently. Demo series use `service=gitops-platform-app` and service scrapes, not per-pod visibility.

DeployLab metrics: `http_requests_total`, `http_request_duration_seconds_bucket`, `_sum`, `_count`, `http_request_errors_total`, standard process metrics including resident memory. HTTP labels method/route/status use bounded routes; health, readiness and metrics scrapes are excluded from normal request series. Demonstration dev observations: ~0.109 req/s, p95 ~4.75 ms, RSS ~37.76 MiB. These are not benchmarks.

## Project-related remote-write configuration — historical record

At project acceptance the receiver used flag `--web.enable-remote-write-receiver`; URL `http://10.10.10.10:9090/api/v1/write`. Host publishing changed from broader `9090:9090` to `10.10.10.10:9090:9090`. Prometheus was recreated with its existing image and persistent volume; no image pull or volume replacement. Existing targets/data were retained, readiness and Grafana internal access worked, Hermes LAN receiver connectivity worked, and Artemis tailnet access to Athena 9090 was refused. The [dedicated forward firewall](security.md) adds the Hermes source restriction; binding alone is not that restriction.

One HTTP 400 out-of-order rejection affected approximately 677 samples. No recurrence was seen in the later window; root cause was not conclusively established.

## Logs

```mermaid
flowchart LR
    AD["Athena Docker logs"] --> AA["Athena Docker Alloy"]
    HD["Hermes Docker logs"] --> HA["Native Hermes Alloy<br/>Docker logging restored"]
    AA --> Loki["Shared Athena Loki"]
    HA -->|LAN :3100| Loki
    Loki --> Grafana["Shared Grafana Explore"]
```

### Temporary project pod-log collection — acceptance record

The shared log diagram excludes project pod sources; they remain documented in the temporary project topology. At acceptance, Alloy `loki.source.kubernetes.gitops_pods` sent workload logs to existing Loki. Relevant labels namespace/pod/container/host/level/service_name/instance identify streams. Log-label fix was merged through config PR #6. DeployLab JSON records contain timestamp, level, event, requestId, method, route, status, durationMs, hostname, version, gitSha. Fresh logs and JSON parsing were confirmed for both production replicas.

```logql
{namespace="gitops-dev", pod=~"deploylab-dev-.*"} | json
```

```logql
{namespace="gitops-prod", pod=~"deploylab-prod-.*"} | json
```

Some Grafana/Loki records classified DEBUG despite application JSON level info. Some error-classified entries were not investigated. Earlier cAdvisor records received Loki HTTP 400 because timestamps were too old. Do not claim all logs were error-free or complete historical replay.

## Alert rules

```mermaid
flowchart LR
    Targets["Shared infrastructure scrape targets"] --> Rule["Existing InstanceDown rule<br/>Athena Prometheus"]
    Rule --> Grafana["Shared Grafana"]
    Rule -.-> Notify["Notification delivery unverified"]
```

The existing infrastructure rule is `InstanceDown` (`up == 0`, for 1m).

### Temporary project alert inventory — acceptance record

The following rules belong to independent project validation and are not permanent infrastructure requirements. All eleven project alerts were removed in the verified 2026-12-13 teardown; the table below preserves their former definitions. GitOps rules source is `observability/prometheus/gitops-alerts.yml`; existing `InstanceDown` must be preserved. Rules were transferred and mounted into existing Prometheus. The existing mounted file was written in place using sudo tee to preserve inode, validated with native promtool, and Prometheus reloaded using SIGHUP. Other monitoring containers were not recreated. Exact live GitOps bind source/destination is not exported: discover it before writing; do not assume it matches the source filename.

| Alert | Expression behavior / duration |
|---|---|
| GitOpsApplicationMetricsUnavailable | failed or absent dev/prod `gitops_services` app target, 2m |
| GitOpsApplicationHigh5xxRate | namespace 5xx rate / total rate with denominator clamp 0.001 > 0.05, 10m |
| GitOpsApplicationHighP95Latency | histogram p95 > 1 second, 10m |
| ArgoCDApplicationUnhealthy | `argocd_app_info` demo app health not Healthy, 5m |
| ArgoCDApplicationOutOfSync | `argocd_app_info` demo app sync not Synced, 10m |
| DeployLabDevMetricsUnavailable | failed or absent `deploylab_pods` dev target, 2m |
| DeployLabDevHigh5xxRate | dev aggregate 5xx/total > 0.05 AND traffic rate > 0, 10m |
| DeployLabDevHighP95Latency | dev aggregate histogram p95 > 1s AND traffic rate > 0, 10m |
| DeployLabProdMetricsUnavailable | failed or absent `deploylab_pods` prod target, 2m |
| DeployLabProdHigh5xxRate | prod aggregate 5xx/total > 0.05 AND traffic rate > 0, 10m |
| DeployLabProdHighP95Latency | prod aggregate histogram p95 > 1s AND traffic rate > 0, 10m |

DeployLab expressions filter `job="deploylab_pods",service="deploylab",namespace="gitops-dev|gitops-prod"` with each environment selected separately; rate windows are `[5m]`, histogram grouped by namespace/le. The exact source expressions are preserved in the configuration repository. Argo alerts currently select `gitops-platform-(dev|prod)` and should not be assumed to cover DeployLab Applications by name.

Final acceptance: 14 targets, all up; 12 rules, all healthy and inactive. These are observations, not fixed future counts. Alert firing/delivery/notification routing were not tested end-to-end; old Telegram history is not proof for these alerts.

## Retained project Grafana dashboard — historical demonstration

The imported project dashboard was retained for interview demonstrations after teardown; it is not evidence of live project telemetry. Its source file `observability/grafana/gitops-platform.json` includes demo and separate DeployLab dev/prod sections. Demo panels: availability, request rate, 5xx ratio, p95 latency, Argo sync/health information. DeployLab sections: per-pod availability, request rate, 5xx percentage, p95 latency, process RSS. Filters distinguish environment/namespace, per-pod identity and service.

5xx ratios use `percentunit` with bounds 0–1 (PR #22). DeployLab idle error queries use `5xx_rate or 0 * total_rate`, divided by `clamp_min(total_rate, 1e-10)` (PR #23), avoiding misleading idle NaN when request series exist. No-traffic latency gaps are expected. Dev observability PR #21 and prod PR #26 extended this existing dashboard.

Import procedure: obtain the reviewed JSON at the desired config revision, open existing Grafana Dashboards → New/Import, prepare the JSON with `${PROMETHEUS_DS_UID}` bound to the actual existing Prometheus datasource UID (not supplied here), upload/paste it, confirm panel datasource mapping, then save and verify environment panels against Prometheus. Preserve other dashboards and datasource settings. Source changes do not auto-import. Dev import/query correction was verified; sibling project status Step 10.8 and observability README explicitly record production import and save. That is acceptance evidence, not a new UI inspection.

## Deferred and operational limits

kube-state-metrics and dependent restart/replica panels/alerts are deliberately deferred; see [decision](kubernetes.md#deferred-kube-state-metrics). Application/Argo observations remain historical evidence of the temporary environment; shared host/Docker telemetry is infrastructure to preserve during later cleanup. Cold boot, complete recovery, sustained performance, alert notifications and hardening remain unverified. See [Alloy authentication](services/alloy.md), [operations](runbooks/observability-troubleshooting.md), and [backups](disaster-recovery.md).
