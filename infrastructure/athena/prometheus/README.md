# Prometheus snapshots and retained integration

The local `alert.rules.yml` reference and [December 6 snapshot](../../../docker/telemetry/prometheus/alert.rules.yml) contain the shared InstanceDown rule. [Prometheus configuration](../../../docker/telemetry/prometheus/prometheus.yml) is a historical snapshot, not a current host export. No live validation was performed here.

Eleven GitOps **Prometheus** project rules were retired December 13; former rule/target totals are historical. The guarded endpoint and original data volume were retained, with remote-write disabled.

Later Floci integration adds a pull scrape from the restricted native Hermes observer. Its eleven enabled-at-acceptance alerts are **Grafana-managed**, not missing definitions to copy into these Prometheus snapshots. Current targets/rules/evaluation and mounted config paths need private inventory; do not require old aggregate counts or remote-write success.

Preserve shared jobs, retention, images and volumes. For future authorized changes, use deployed native validators against complete current configuration and the established reload method; do not apply old snapshots wholesale. See [observability](../../../docs/observability.md), [configuration inventory](../../../docs/configuration-exports.md) and [troubleshooting](../../../docs/runbooks/observability-troubleshooting.md).
