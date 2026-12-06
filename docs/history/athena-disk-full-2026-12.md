# Athena disk exhaustion incident

**Date:** December 6, 2026  
**Host:** Athena (VM 102)  
**Status:** Recovered; follow-up work remains

## Summary

Athena's root filesystem filled because its 15 GiB logical volume had not been extended to use the remaining 15 GiB in its volume group. Prometheus, Loki, and Grafana entered restart loops. Their logs reported `no space left on device`; Docker inspection showed `OOMKilled=false` for all three, so the available evidence points to disk exhaustion rather than memory pressure.

The outage interrupted metrics and log collection. Hermes Alloy reported dropping 575 log entries at 03:46 UTC after its connection to Loki was refused. Those entries were not recovered. The exact beginning and total duration of the telemetry gap have not been established.

## Timeline

Times below are from the supplied host outputs and operator report.

| Time | Event |
| --- | --- |
| 03:37–03:38 UTC (09:07–09:08 IST) | Apollo and Hermes booted within about one minute of each other. Whether this reboot was operator-initiated is unknown. |
| By 03:46 UTC | Athena root filesystem was full; Prometheus, Loki, and Grafana restarted repeatedly. Logs showed failed writes caused by `no space left on device`. |
| 03:46 UTC (09:16 IST) | Hermes Alloy reported dropping 575 entries after Loki refused the connection. |
| Time not recorded | Root logical volume was extended online from 15 GiB to 30 GiB, including filesystem resize. |
| 04:49 UTC (10:19 IST) | Athena observability containers started after the repair. |
| After recovery | Root showed about 15 GiB used and 14 GiB available. Prometheus, Loki, and Grafana stayed up for at least 24 minutes; Prometheus targets returned up. |
| Later verification | An operator-generated Hermes `logtest` reached Loki within seconds. Loki had no recent errors, and Alloy's sent counter was 118. |
| December 6, 07:08 UTC | Hermes Alloy was restarted after switching its Loki endpoint to Athena's private bridge. Its journal shows Loki rejected a replayed Codexa entry timestamped November 7 because the entry exceeded Loki's configured age limit. |

## Impact and recovery

- Metrics and logs were unavailable while the telemetry services could not write to disk. The exact gap boundaries remain unknown.
- The 575 entries dropped during the Loki connection refusal are considered lost.
- The logical volume was extended with `lvextend -r` to consume the volume group's free extents. The filesystem resize completed online.
- Prometheus, Loki, and Grafana recovered. Prometheus returned eight active target series with `up=1`; Grafana's health endpoint reported its database OK; Loki's readiness endpoint returned HTTP 200.
- Fresh post-repair VM 101 and VM 102 backups completed on December 6. Both were snapshot-mode, crash-consistent backups because the guest agents were unavailable or disabled. The archives were not restore-tested.

## Follow-up

- Configure and verify disk-usage alerting and an external heartbeat so monitoring failure is detected outside Athena.
- Keep Prometheus retention bounded and review storage growth. The deployed configuration sets 15 days and a 7 GiB TSDB block-size cap; Loki retention is 168 hours with compactor retention enabled.
- Hermes log delivery was verified with `logtest`, but K3s workloads running under containerd are not currently included in the Docker log collection path. Track that as a Phase 5 observability gap.
- Hermes now targets Loki over Athena's private bridge; Hermes reports Loki readiness HTTP 200 and Alloy active after restart. A stale Codexa log replay was rejected with HTTP 400 by Loki's old-sample limit. Verify that fresh post-restart entries arrive; this rejection is separate from the 575 entries dropped during the outage.
- Verify the off-host copy of the post-repair backups and record that restore testing remains outstanding.
- Establish the outage start and end from retained filesystem metrics or host journals if available. Do not infer them from the restart count alone.
- Apollo's retained journal has no boot recorded between November 2 and December 6; its backup scheduler journal has no entries for November 30–December 2. This is consistent with the December 1 backup being missed while the host was unavailable, but the available logs do not establish why the host was unavailable or whether journal data is complete. The configured job had `repeat-missed 0`.
- Hermes Alloy's live unit does not order startup after `tailscaled.service`. It has `Restart=always` with a 100 ms restart delay, which should retry a failed startup. The earlier bind error after a November 2 boot remains an observed transient; no persistent failure was established. A proposed ordering drop-in is exported but has not been applied.
