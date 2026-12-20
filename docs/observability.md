# Centralized observability

Athena provides shared Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. Hermes retains native Alloy and host/Docker telemetry plus the dedicated Floci observer. Latest project closeout evidence is December 20, 2026; no current health, target total or rule state was measured here. [Status](STATUS.md) defines the evidence boundary.

## Shared storage and configuration

Preserve the existing telemetry Compose project and Prometheus/Grafana/Loki/Alloy persistent state. Recorded retention is Prometheus 15 days with a 7 GiB block cap, Loki seven days and bounded Docker log rotation. These settings and current volume capacity require verification; Prometheus WAL/head and collector buffers consume additional space. December snapshots remain historical and are not a deployable current export.

Grafana uses the existing internal Prometheus/Loki datasources. No second Prometheus, Grafana, Loki, Alloy or Alertmanager is required. **Prometheus remote-write remains disabled.**

## Metrics

```mermaid
flowchart LR
    Hosts["Shared host / Docker exporters"] --> Prom["Existing Athena Prometheus / remote-write disabled"]
    Floci["Private Floci describe-only APIs"] --> Observer["Native Hermes Floci observer"]
    App["Actual project ALB readiness / application metrics"] --> Observer
    Observer -->|private endpoint scraped by Athena| Prom
    Prom --> Grafana["Grafana shared / dedicated Floci dashboard"]
    Scope["Application scope: exactly one member; failed or stale collection absent"] -.-> Observer
```

The observer uses approved private describe-only Floci APIs plus the actual ALB readiness/application metrics path. It exposes collector freshness/health, infrastructure and application readiness and bounded project metrics; Athena scrapes its private endpoint through the source guard.

Application scope is explicitly single-instance: desired and actual membership must both equal one. Invalid scope, failed or stale collection leaves application samples absent rather than manufacturing healthy values. Application counters reset on guest replacement; idle p95 is not meaningful. Collector health, application readiness and controller state are separate signals. Historical shared target counts are not present totals.

## Logs

```mermaid
flowchart LR
    HD["Hermes host Docker logs"] --> HA["Existing native Hermes Alloy"]
    AD["Athena Docker logs"] --> AA["Existing Athena Alloy"]
    Guest["Project guest application file"] --> Observer["Floci observer / fixed bounded reader"]
    Observer --> Sanitize["Field / event allowlist before storage"]
    Sanitize --> Spool[("Persistent sanitized spool / cursors")]
    Spool --> HA
    HA --> Loki["Shared Athena Loki"]
    AA --> Loki
    Loki --> Grafana["Grafana Explore / project dashboard"]
    Events["Controller-event path / genuine delivery acceptance deferred"] -.-> Spool
    Gaps["Rotation / terminal-write gaps; no complete or exactly-once guarantee"] -.-> Observer
```

A fixed bounded non-root guest-file reader selects owned application guests. Field/event allowlisting occurs before persistent host storage; raw messages, arbitrary headers/paths and credentials are not forwarded. Persistent sanitized batches and cursors feed the existing native Alloy file pipeline into Loki. Preserve Alloy positions and collector state; do not silently reset corrupt state.

Recorded default spool bounds are 32 MiB, 2,048 batches or seven days. Limits bound host storage but do not prove Loki ingestion. Monitor backlog, dropped bytes, gaps and evictions. Guest file rotation, startup logs and terminal writes around guest removal remain incomplete/deferred. Crash replay handling does not promise exactly-once Loki delivery or complete logs.

Controller event outbox/receiver support is implemented separately, but genuine controller-event delivery acceptance remains deferred. An idle controller is not stale: alert only on explicit failure or an active operation exceeding its deadline, never merely last-event age.

## Dashboards, rules and notifications

```mermaid
flowchart LR
    Targets["Shared infrastructure metrics"] --> PromRules["Prometheus infrastructure rules / InstanceDown"]
    Observer["Floci observer metrics"] --> Prom["Existing Prometheus"]
    Prom --> GrafRules["Grafana Floci rules / eleven enabled at acceptance"]
    GrafRules --> Receiver["Existing reviewed contact point"]
    Receiver --> Telegram["Telegram firing / resolved confirmed December 17"]
    PromRules -.-> Other["Shared rule notification delivery not established here"]
    Limits["Dated acceptance / no current rule-state assertion"] -.-> GrafRules
```

| Monitoring asset | Lifecycle and evidence |
|---|---|
| Shared infrastructure Prometheus rules, including InstanceDown | Preserve existing shared rules; current loading/evaluation and universal notification coverage unverified |
| GitOps project Prometheus rules | Eleven removed at December 13 retirement; former counts are historical |
| Historical GitOps Grafana dashboard | Retained for demonstrations; empty/stale panels do not establish a service fault or active workloads |
| Dedicated Floci Grafana dashboard | Imported/queried at acceptance; source remains in AWS project |
| Floci Grafana alert group | Eleven rules enabled, healthy/normal evaluation at acceptance; current state unverified |
| Telegram contact/routing | Operator-confirmed firing December 17 at 21:31 IST and resolution at 21:36 IST; scoped to Floci notification acceptance |

The Floci rules are Grafana-managed and distinct from the retired eleven GitOps Prometheus rules. Preserve existing contact points/shared routing. The synthetic notification helper's confirmation-format failure remains historical alongside the separate operator delivery confirmation; it was not silently relabeled successful. Test objects were resolved/removed at acceptance.

## Limits and canonical sources

A short collector sample recorded 63.2 MiB against a 256 MiB cap and 21.5% of one CPU against a 25% cap. It is not a sustained capacity result. Resource/storage/retention soak, complete startup/terminal logs and genuine controller-event acceptance remain deferred. Full recovery/cold boot and present collection health are unverified.

For exact dashboard, rule expressions, collector design and activation history, authorized maintainers should use [AWS observability](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/floci-observability.md). Use [GitOps observability](https://github.com/SwapnajXD/gitops-platform-config/blob/main/observability/README.md) only for retired integration or an approved future redeployment. These are public source references; private activation receipts remain excluded. See [troubleshooting](runbooks/observability-troubleshooting.md), [configuration inventory](configuration-exports.md) and [recovery](disaster-recovery.md).
