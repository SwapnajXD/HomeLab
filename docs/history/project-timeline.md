# Project timeline

This timeline is the concise chronology for the current project. Detailed command-level records remain in [rebuild history](rebuild-history.md); superseded changelog and preflight snapshots are preserved under [`archive/documentation`](../../archive/documentation/README.md).

| Date | Milestone | Current significance |
|---|---|---|
| 2026-09-12 | Olympus HomeLab V2 rebuild | Hermes became the single-node K3s host; Athena became observability-focused; Hestia was retired after backup verification. |
| 2026-09-14 | Resource and telemetry integration | Athena set to 2 vCPU/2 GiB; Hermes to 4 vCPU/6 GiB. Hermes host/Docker metrics and Docker logs were integrated with Athena. |
| 2026-10-09 | Post-migration docs synchronized | Athena VM 100 to VM 102 migration and retained telemetry data were documented from the operator's account. |
| 2026-12-06 | Athena disk exhaustion and recovery | Root LV expanded online from 15 GiB to 30 GiB. Telemetry recovered; Hermes Alloy endpoint moved to the private bridge and recent log delivery was observed. |
| 2026-12-06 | Backup and hardware evidence | Post-repair local VM101/102 backups passed `zstd -t`. Apollo's unsafe-shutdown and SATA SMART baselines were recorded; power cause, off-host copy and restore testing remain unresolved. |

## Current state

Apollo hosts Athena VM 102 and Hermes VM 101. Athena runs the telemetry stack; Hermes runs single-node K3s and on-demand Floci. The current README and topic guides describe the architecture and limitations. Do not use the archived V1 roadmap/changelog as current deployment guidance.

Events before September 2026 are covered in [rebuild history](rebuild-history.md), [postmortems](postmortems.md), and [retired services](retired-services.md). The dates above reflect the records supplied; they are not independent host verification.
