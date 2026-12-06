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
| December 6, by 03:46 UTC | Athena root filesystem was full; Prometheus, Loki, and Grafana restarted repeatedly. Logs showed failed writes caused by `no space left on device`. |
| 03:46 UTC (09:16 IST) | Hermes Alloy reported dropping 575 entries after Loki refused the connection. |
| Time not recorded | Root logical volume was extended online from 15 GiB to 30 GiB, including filesystem resize. |
| 04:49 UTC (10:19 IST) | Athena observability containers started after the repair. |
| After recovery | Root showed about 15 GiB used and 14 GiB available. Prometheus, Loki, and Grafana stayed up for at least 24 minutes; Prometheus targets returned up. |
| Later verification | An operator-generated Hermes `logtest` reached Loki within seconds. Loki had no recent errors, and Alloy's sent counter was 118. |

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
- Verify the off-host copy of the post-repair backups and record that restore testing remains outstanding.
- Establish the outage start and end from retained filesystem metrics or host journals if available. Do not infer them from the restart count alone.
