# Retained observability troubleshooting

Use logical host/service ownership from [inventory](../infrastructure.md). No host inspection, reload/restart or acceptance rerun occurred for this documentation. Keep actual endpoints, credentials, profiles, raw logs and receipts private.

## Shared baseline

For a future authorized inspection, distinguish process state, endpoint readiness, sample/log freshness and dashboard query results. Check Athena's intended telemetry services, existing volume identities, actual config mounts/arguments, retention and per-volume free space. A running container or historical target count cannot establish current collection health.

Check existing internal Grafana Prometheus/Loki datasources separately from restricted browser/host access. Prometheus remote-write remains disabled: do not treat its absence as a fault or require a successful write as recovery evidence. Investigate transient readiness failures against a current observation window rather than converting old failures into current outages.

## Native Floci observer and Alloy

Inspect effective observer/guard/Alloy service dependencies, latest collector success/freshness, private scrape endpoint and Athena source authorization. Keep original host/Docker collection and the additive file pipeline intact. Do not introduce another collector stack or substitute a synthetic example for installed private configuration.

Differentiate describe-API failure, invalid single-instance scope, application readiness failure, missing application metrics and stale collection. Missing samples must remain visible as missing; do not inject unconditional zero/healthy values. Idle p95 gaps and replacement counter resets are expected behaviors, not proof of a broken dashboard.

Trace the owned guest application file through its fixed bounded reader, sanitization, persistent batch/cursor and existing Alloy positions to fresh Loki records. Inspect gap/drop/eviction/backlog/source-size signals and storage headroom without publishing raw records. Spool eviction is not proof of ingestion; do not delete cursors or reset corrupt state. Complete terminal/startup logs and guest-file rotation remain limitations.

Controller event transport has separate outbox/receiver/ACL ownership. Genuine event-delivery acceptance is deferred. An idle controller can remain idle indefinitely; do not alert on last-event age. A source event or local spool file alone does not prove Loki delivery.

## Grafana and alerting

Use the dedicated Floci dashboard and source expressions from the [AWS observability guide](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/floci-observability.md), a public source reference. Confirm current datasource mapping and actual rule evaluation without assuming eleven rules are presently healthy. The eleven enabled-at-acceptance Floci rules are Grafana-managed; retired GitOps rules were Prometheus-managed.

December 17 Telegram firing/resolved delivery is accepted historical evidence, not a current contact-point test or coverage for every rule family. Do not rerun synthetic notification tests for documentation. Preserve shared routing, accepted idle-safe overdue logic and real NoData/Error behavior.

## Restricted access diagnosis

Approved Android Grafana access was accepted December 20 using the narrow persistent IPv4 exception. Do not add the device to broader operator/log source sets or bypass restrictions to diagnose an old symptom. Pre-existing IPv6 unavailability remains a limitation. Keep Grafana application authentication separate from network reachability. See [security](../security.md) and [firewall recovery](firewall-recovery.md).

## Retired Kubernetes telemetry

Project observer credentials/RBAC/renewal, pod discovery, NodePorts and alert rules were removed December 13. Missing project signals or empty historical-dashboard panels are expected after retirement. Do not renew old tokens, re-enable remote-write or bootstrap removed Applications as routine troubleshooting. Use [project redeployment references](../project-validation.md#maintainer-source-index) only for a newly approved deployment, preserving retained Floci integrations.

Any later config recovery must stage and validate the complete current candidate with the deployed tooling before an authorized reload; see [recovery](../disaster-recovery.md) and [configuration inventory](../configuration-exports.md). This guide does not authorize service actions.
