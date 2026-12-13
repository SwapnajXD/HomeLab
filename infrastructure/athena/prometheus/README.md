# Prometheus configuration

`alert.rules.yml` remains as a reference copy; the operator supplied a current rule snapshot in `docker/telemetry/prometheus/alert.rules.yml` on 2026-12-06. Neither file has been validated against the running Prometheus process.

The current V2 [`prometheus.yml`](../../../docker/telemetry/prometheus/prometheus.yml) snapshot and a redacted Proxmox exporter example are under `docker/telemetry/prometheus/`. The older three-target configuration is archived at [the original telemetry snapshot](../../../archive/v1/docker-compose/telemetry/prometheus/prometheus.yml). Prometheus returned eight `up` series on 2026-12-06; see [observability](../../../docs/observability.md).

After importing and reviewing the current files, validate with the deployed Prometheus version before updating the running stack.

## Later GitOps integration

These GitOps/DeployLab rules are a temporary project acceptance record, separate from the shared InstanceDown rule. [GitOps/DeployLab teardown was verified complete on 2026-12-13](../../../docs/project-validation.md): eleven project alerts removed, receiver disabled, eight shared targets healthy and original data volume retained. The guarded Prometheus LAN endpoint remains. Detailed alert names/counts below describe historical acceptance, not current project rules.

The two local InstanceDown-only snapshots above predate the GitOps and DeployLab rule additions. Acceptance records native promtool validation, in-place mounted-file writes and SIGHUP reload, with 12 total healthy/inactive rules including InstanceDown. The authoritative platform expressions are in the configuration repository; the exact additional live bind path remains unexported. See [rules and operational details](../../../docs/observability.md#alert-rules).
