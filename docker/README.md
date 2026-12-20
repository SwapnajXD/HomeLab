# Docker documentation and snapshots

[telemetry/](telemetry/) contains sanitized December 6 Athena Compose/Prometheus/Loki/Alloy snapshots. They describe the recorded V2 baseline but omit later accepted integrations/access changes and are not a current complete deployable export. Preserve existing project/volume identity and review actual host configuration before any separately authorized maintenance.

Persistent Floci runs separately on Hermes under `floci-persistent.service`, Docker restart `no`. Compose is not the ordinary recovery owner; see [Floci lifecycle](../docs/services/floci.md).

[V1 deployments](../archive/v1/docker-compose/) retain older Promtail and retired services as history. They must not be relabeled as current. See [observability](../docs/observability.md), [configuration inventory](../docs/configuration-exports.md) and [status](../docs/STATUS.md).
