# Prometheus configuration

`alert.rules.yml` remains as a reference copy; the operator supplied a current rule snapshot in `docker/telemetry/prometheus/alert.rules.yml` on 2026-12-06. Neither file has been validated against the running Prometheus process.

The current V2 [`prometheus.yml`](../../../docker/telemetry/prometheus/prometheus.yml) snapshot and a redacted Proxmox exporter example are under `docker/telemetry/prometheus/`. The older three-target configuration is archived at [the original telemetry snapshot](../../../archive/v1/docker-compose/telemetry/prometheus/prometheus.yml). Prometheus returned eight `up` series on 2026-12-06; see [observability](../../../docs/observability.md).

After importing and reviewing the current files, validate with the deployed Prometheus version before updating the running stack.
