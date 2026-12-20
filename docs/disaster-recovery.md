# Backup, recovery and service restart boundaries

Latest evidence is December 20, 2026. Separate historical controlled Floci recovery from untested cold boot, host restoration and full disaster recovery. No backup, restore, restart, credential operation or infrastructure command was executed for this documentation synchronization. No guaranteed RPO/RTO is established.

## Existing protection and historical acceptance

Apollo's recorded all-guest monthly snapshot/zstd job targets a separate local disk on Apollo, not off-host/off-site storage. Select actual archives using guest type/identity, date and logs: Hermes QEMU VM101 is not retired Hestia LXC101, and removed Athena VM100 is not current VM102. Historical archive sizes/compression checks do not establish current integrity or application consistency. Guest-agent configuration does not prove freeze/runtime behavior.

A verified Floci cold backup preceded one guarded existing-container start. Readability/checksum acceptance is historical protection evidence, not proof of full-host restoration. Existing container/data/read-only catalog and protected state/history were preserved. One controlled systemd restart recovered the application in **39.729 seconds against 300 seconds**. It is not a host reboot, zero downtime or an outage-duration measurement. Earlier catalog maintenance exceeded the budget and remains a limitation.

## Planned isolated VM and SQLite recovery — untested

1. Inspect actual VM/CT inventory, storage capacity and backup logs; select a genuine current QEMU recovery point and retain private checksums/evidence. Independently check archive readability and identify its configuration age.
2. Use an unused guest identity and isolated network/egress; do not overwrite an original VM. Prevent duplicate LAN/Tailscale/Kubernetes identities, GitOps reconciliation, backend writers and collector identities before boot or reconnecting.
3. Recover the installed k3s version/configuration with a consistent SQLite datastore, server token and protected configuration/certificate material. A live copy of only the DB can omit WAL state; use a compatible consistent-backup mechanism or separately approved maintenance. Do not use etcd snapshot procedures for this observed SQLite cluster.
4. Validate intended retained cluster components, Argo CD and actual storage without expecting retired project Applications, NodePorts or observer renewal. Control repository reconciliation/pruning before reconnecting.
5. Restore intended current telemetry/guards and persistent Floci recovery material. An old VM image can resurrect retired GitOps workloads or omit later Floci supervision/monitoring/mobile guards; reconcile lifecycle before exposure. Keep both original and restored systems from concurrent external writes.
6. Validate actual application, collection, firewall and identity behavior in isolation. Fence the original before deliberate cutover and record measured results. Full VM/host restoration remains untested until a separately approved exercise establishes it.

## Floci maintenance, cold backup and recovery

Use the accepted supervisor as sole lifecycle owner, with Docker restart `no`. Follow the canonical [AWS operational runbook](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/runbook.md) and [supervisor behavior](https://github.com/SwapnajXD/aws-iac-platform/blob/main/supervision/floci/README.md) in the public AWS repository. Do not recreate/pull/replace the container through Compose as ordinary recovery.

A future approved procedure establishes fresh exclusive maintenance ownership, checks private preservation guards, uses durable maintenance controls and confirms the existing container is stopped before cold backup. Preserve data, read-only combined catalog, private profile and acceptance receipt. A stop timeout does not prove shutdown; do not force-kill or blindly repeat start/stop.

Resume through supervisor controls only after backup/preservation review. Startup may cause ASG-managed guest replacement; verify selected release, actual ALB application/targets, private backend/history/locking and unrelated resources. Do not require obsolete guest IDs, edit state/storage to force a match, or replay the archived maintenance lease. Detach is a separate invocation-bound operation; bare unit stop shuts down Floci.

Release A was restored at final acceptance. Exactly one project ASG was removed/recreated during the scoped cycle; full environment destroy is not equivalent recovery or cleanup. Backend recovery/migration remains a separate project procedure.

## Shared telemetry/configuration recovery

Preserve current configuration, existing images, volume identities, collector cursors/spool and Alloy positions before selecting a recovery point. Old Docker-only Alloy backups and December Compose/rule snapshots omit later integrations. Do not restore them wholesale over retained Floci collection, Grafana rules or the accepted Android exception.

A future authorized config recovery must identify actual mounts/arguments and dependencies, stage the complete reviewed candidate, use the deployed native validators and then apply the established reload method. Bind-mounted files may require preserving their inode. Environment/unit/flag/port changes need different handling from config reload; do not restart an entire telemetry stack merely to test dependencies. Never delete volumes or implicitly pull mutable images.

Verify shared targets and fresh Floci metrics/logs against current intended inventory, not historical totals. Prometheus remote-write stays disabled; success checks must not require re-enabling it. Floci alerts are Grafana-managed, not restored from retired GitOps Prometheus rule files. Current credential/config/guard recovery remains untested here.

Use [dedicated firewall recovery](runbooks/firewall-recovery.md); never flush global rulesets or replay the old Android correction. Preserve its accepted persistent exception and narrow ownership. Retired GitOps workload restoration/rollback belongs in the project runbook, not the permanent infrastructure recovery baseline.

```mermaid
flowchart TB
    Incident["Recovery decision / preserve evidence"] --> VM["VM / host disaster recovery: planned and untested"]
    VM --> Archive["Verify actual QEMU archive / exclude retired LXC"]
    Archive --> Isolate["Restore unused guest identity / isolate network and egress"]
    Isolate --> Cluster["Consistent SQLite / token / intended shared services"]
    Cluster --> Validate["Validate guards / telemetry / identities before cutover"]
    Incident --> Maintenance["Floci maintenance: canonical supervisor procedure"]
    Maintenance --> Cold["Confirm stopped container / cold backup data, catalog and private profile"]
    Cold --> Resume["Guarded same-container resume / verify actual application and preservation"]
    Evidence["Controlled restart accepted: 39.729s / 300s; not host disaster recovery"] -.-> Resume
    Limits["Local backups only / full restore and cold boot unverified"] -.-> VM
```

Apollo reliability, backup integrity/off-host protection, current protection coverage and cold boot remain open. Dated migration/power/disk reports and the original completion report are preserved unchanged; see [history](history/) and [status](STATUS.md).
