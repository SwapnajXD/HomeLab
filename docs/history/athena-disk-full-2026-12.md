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
- The operator later verified all seven checked archives with `zstd -t`, including both post-repair archives. This verifies compression integrity only; no restore/boot test has been performed. The post-repair archives have not yet been confirmed off-host.

## Apollo power and storage follow-up

Operator-supplied checks on December 6 strengthen the evidence for repeated unclean shutdowns, though they do not identify whether the cause is mains power, a PSU fault, overheating, or a forced reset:

- NVMe SMART reported 1,510 unsafe shutdowns over 3,259 power cycles, with zero media errors and 11% percentage used.
- The SATA backup disk reported SMART overall health `PASSED`, but attribute 187 (`Reported_Uncorrect`) had raw value 62,732 and normalized value 1; attribute 5 showed 22 reallocated sectors; attribute 199 showed 401 CRC errors. Pending and offline-uncorrectable sectors were zero. The drive should not be the only backup copy.
- The SATA device was previously identified by `lsblk` as Seagate `ST3250318AS`; the long SMART self-test and follow-up error/self-test-log checks remain pending.
- `dmesg` had no reported I/O errors. The root filesystem required orphan cleanup and the SATA filesystem journal required recovery after the abrupt stop.
- Five renamed `.journal~` files failed journal verification. The operator reports that one, renamed during the December 6 boot, is corrupt from byte 5,616 and likely corresponds to the missing November 2–8 boot journal. This limits conclusions from the missing boot record.

Record these as baselines for trend checks: SATA attribute 187 raw 62,732; attribute 199 raw 401; attribute 5 raw 22; NVMe unsafe shutdowns 1,510. Rising CRC errors would point toward checking the SATA cable/connectors; rising uncorrectable or reallocated counts would increase concern about the disk itself. These values were operator-supplied and were not re-read during this documentation update.

## Follow-up

- Configure and verify disk-usage alerting and an external heartbeat so monitoring failure is detected outside Athena.
- Keep Prometheus retention bounded and review storage growth. The deployed configuration sets 15 days and a 7 GiB TSDB block-size cap; Loki retention is 168 hours with compactor retention enabled.
- Hermes log delivery was verified with `logtest` and a Loki query returning 60 `{host="hermes"}` entries within a five-minute window after the endpoint change. K3s workloads running under containerd are not currently included in the Docker log collection path.
- Hermes now targets Loki over Athena's private bridge; Hermes reported Loki readiness HTTP 200 and Alloy active after restart. A stale Codexa log replay was rejected with HTTP 400 by Loki's old-sample limit. This rejection is separate from the 575 entries dropped during the outage.
- Verify the off-host copy of the post-repair backups and record that restore testing remains outstanding.
- Establish the outage start and end from retained filesystem metrics or host journals if available. Do not infer them from the restart count alone.
- Copy verified archives to Artemis or another independent target, compare SHA-256 hashes, and keep the SATA disk out of the sole-copy role.
- Apollo's retained journal has no boot recorded between November 2 and December 6; its backup scheduler journal has no entries for November 30–December 2. This is consistent with the December 1 backup being missed while the host was unavailable, but the available logs do not establish why the host was unavailable or whether journal data is complete. The configured job had `repeat-missed 0`.
- Hermes Alloy's live unit now orders startup after `tailscaled.service`; it has `Restart=always` with a 100 ms restart delay. The earlier bind error after a November 2 boot remains an observed transient; no persistent failure was established.
