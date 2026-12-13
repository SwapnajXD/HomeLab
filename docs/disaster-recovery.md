# Backup and disaster recovery

**Recovery procedures below are planned and untested. No VM restore, backup execution, credential renewal, service restart or infrastructure change was performed during this documentation update.** Existing local backup coverage is not tested disaster recovery; no guaranteed RPO/RTO is established.

## Recovery scope and project lifecycle

Recover Apollo/VM infrastructure, shared k3s/Floci capacity, central observability and host/Docker telemetry according to actual retained configuration. Restoring a VM backup may also restore temporary project resources; isolate it before reconnecting or allowing GitOps reconciliation. Project Argo/workload/observer/rule checks below preserve the **historical project-era recovery profile**, not permanent HomeLab recovery requirements. GitOps Platform and DeployLab teardown was verified complete on 2026-12-13; no restoration is claimed. Project Applications/RBAC/credentials/renewal/NodePorts/Hermes rules and alerts were removed, while Argo CD and shared services remain operational. Restore only deliberately retained configuration; do not re-enable obsolete project integration or remote-write from an old backup. Floci remains installed but stopped. See [lifecycle and ownership](project-validation.md).

## Current protection and evidence limits

Apollo's monthly all-guest snapshot job uses zstd and destination `Storage`, a separate `sda` ext4 disk on the same Apollo host. Observed Hermes QEMU archives: Oct 1 2026 (~5.14 GB), Nov 1 (~6.2 GB), Dec 6 (~6.3 GB, approximately 5.87 GiB). July–September ID-101 archives were retired Hestia LXC, not Hermes QEMU. The older December 6 HomeLab record reports approximately 5.9 GB and compression checks; units/rounding explain some size difference, and sizes must not be used as archive identity.

Earlier records report `zstd -t` passes on seven archives. A pre-existing local-only report, `docs/history/post-fix-verification.md`, records three December archive checks and hashes; that report is excluded from this documentation commit and is not a published repository dependency. Later GitOps acceptance explicitly leaves integrity unverified. Preserve these evidence boundaries: operator-reported compression checks are not independent archive/application integrity verification, and no full VM restoration was performed. Do not silently replace one evidence statement with another.

Known dated filename for Hermes from the December report: `vzdump-qemu-101-2026_12_06-10_44_29.vma.zst`. Inspect the actual archive listing, guest type/ID/date and backup log before selecting it; historical record timing differs across summary completion/start times. Do not invent October/November basenames. Backup schedule excerpt shows `repeat-missed 0`, with no prune policy in the exported excerpt. No schedule change was made.

QEMU agent was enabled in VM101 config, but runtime operation is unverified; older December evidence reports inactive agent and skipped freeze. VM102 previously had freeze disabled. Treat recorded snapshots as potentially crash-consistent. Apollo's SATA SMART concerns and power reliability are retained in [hardware history](history/apollo-power-loss-2026-09.md). A separate local disk is not off-host/off-site protection.

## Planned isolated Hermes VM recovery — project-era profile

1. On Apollo inspect current VM/CT inventory and `/mnt/pve/Storage/dump/`. Select an actual **QEMU VM101** archive and retain its log, timestamp, checksum and expected guest/config version. Exclude LXC101 and VM100 artifacts. Verify compressed-stream integrity separately from restore behavior. Preserve a secure recovery copy; no off-host copy is currently established.
2. Choose an unused **isolated** VM ID after checking both VM and CT inventories; no fixed recovery ID is assumed. Restore through the Proxmox restore workflow to that ID with NIC disconnected or on an isolated bridge. This is a disk-consuming, service-impacting recovery operation requiring a reviewed storage/network plan. Do not overwrite VM101.
3. Keep the restored server isolated before boot. Avoid duplicate LAN/Tailscale IPs, hostnames, tailnet identities, Kubernetes node/cluster identities and external reconciliation. Do not allow original and restored clusters to write the same external state, receive traffic or reconcile simultaneously. Tailscale and outbound GitHub/Athena/emulator connectivity need deliberate isolation as well as LAN separation.
4. Inspect restored k3s version/config and `systemctl status k3s`; verify the NodePort guard dependency and datastore paths. Ensure the SQLite datastore is available and consistent, and its server token/configuration are preserved securely. Do not expose cluster credentials. Do not use etcd snapshot restore commands.
5. Verify k3s starts, API becomes ready and node/pods reach expected state in isolation. Use the [read-only health commands](operations.md). Check namespaces and actual PV/PVC inventory; none were required by accepted demo/DeployLab workloads, but future workloads may differ.
6. Only when an operator has controlled egress and identity conflicts, validate Argo credentials/repository access and desired revision. Check all six expected Applications and reconciliation results. Do not interpret an old cached Synced status as proof. Avoid unreviewed pruning on first restored reconciliation.
7. Verify workload replicas, exact image references, `/healthz`, `/readyz`, release metadata, service/ingress/NodePort configuration, metrics, observer RBAC/token renewal dependencies and fresh Loki delivery. Athena may remain isolated from the restored VM until validation; use a controlled validation path and prevent duplicate metric/log identity confusion.
8. Record restoration results, data checks and measured times. Reconnect the restored server only after successful validation and an explicit cutover plan with the original server fenced/disconnected. Confirm guards, addresses, Tailscale access, Argo reconciliation, dashboards and alerts again after cutover. This plan does not claim the restore has been tested.

## SQLite-compatible datastore backup/recovery requirements

The observed datastore is `/var/lib/rancher/k3s/server/db/state.db` with WAL/SHM sidecars; no etcd snapshot directory was seen. A live copy of only state.db can omit committed WAL state. A consistent SQLite backup must use an appropriate SQLite online-backup mechanism or a maintenance window that stops k3s before taking the consistent datastore copy. Stopping k3s is disruptive and is not authorized by this documentation task. Do not invent a hot-copy shell command as a validated backup procedure.

Locate and preserve the actual k3s server token, `/etc/rancher/k3s/` configuration and relevant server manifests/certificates/encryption material in restricted, protected recovery storage. The exact live token path was not inspected here; confirm it from the installed server configuration without exposing its value. Record the installed version and exact recovery-point scope. Restoration must use a version-compatible, isolated environment and follow the installation's actual layout; validate DB/API/workloads before cutover. Never commit token, CA/private key or database contents. This procedure is untested.

## Alloy configuration restoration — service-impacting, untested

Inspect effective systemd configuration, file ownership, backups and active config before selecting `/root/alloy-gitops-backup/config.alloy`, `config.before-clusterip-fix.alloy`, or `config.before-deploylab.alloy`. Preserve the current file as a new protected recovery copy first. Compare pipelines: an older backup may omit ClusterIP scraping, DeployLab, Docker logging or the current Loki writer. Do not load `/etc/alloy/config.deploylab-candidate.alloy` merely because it exists.

Stage the selected complete config in a root-controlled location, restore active ownership `root:alloy`/0640, validate natively with required nonsecret environment, and only then install at `/etc/alloy/config.alloy`. A later authorized `sudo systemctl reload alloy` uses the recorded SIGHUP reload capability; confirm the effective unit supports it. Environment/drop-in changes require daemon-reload and a controlled restart instead. Verify service logs, target freshness and Loki delivery; revert to the preserved recovery copy if validation fails. No restore/reload was executed here.

## Observer renewal recovery — credential-changing and service-impacting, untested

Inspect timer/service journal and RBAC first, distinguishing expired token (401), denied action (403) and network/TLS errors. Confirm k3s is healthy and `argocd/alloy-observer` still exists. Check renewal script trust, `/etc/alloy` ownership/temp-file behavior and kubeconfig exec-plugin boundary before running root renewal; the implementation is not fully hardened.

After an operator reviews and authorizes recovery, starting `alloy-observer-renew.service` requests a fresh token and triggers Alloy try-restart via ExecStartPost. Confirm completion, new file `alloy:alloy`/0600, service-list access as alloy, next timer run, metrics and fresh logs. Never print tokens or replace observer identity with admin kubeconfig. If the script fails, preserve its failure evidence and repair through reviewed source/configuration; do not run an invented token-generation command from a runbook. No renewal was performed here.

## Prometheus configuration/rule recovery — service-impacting, untested

1. On Athena inspect `docker compose ps`, Prometheus mounts/arguments and existing volume identity from the live telemetry directory. Preserve `telemetry_prometheus_data` and the existing image. Do not use `down -v`, replace the persistent volume or pull a newer `latest` image during config recovery.
2. Inspect `/home/ops/gitops-observability-backup` (0700) and choose a real historical config copy by content/timestamp. Exact Compose/iptables backup filenames are unexported. Preserve active config first, then stage/review the selected recovery version while retaining other targets and mounted files.
3. For alert rollback, known copy `/home/ops/gitops-observability-backup/gitops-alerts.before-prod.yml` predates production rules. Restoring it can intentionally remove production coverage; record that effect. Discover the actual live GitOps rule mount source/destination; no exact path is assumed.
4. Validate staged Prometheus config and all rule files with the deployed native promtool. For a bind-mounted rules file, write the reviewed content into the existing file (for example with sudo tee) to preserve inode; do not replace its inode behind an existing file bind mount. Revalidate the installed file inside the running `prometheus` container.
5. An authorized `docker kill --signal=HUP prometheus` reloads Prometheus configuration (service-impacting). If flags/published ports changed, config reload alone does not apply them; plan recreation of **only** prometheus with its existing image/volume. Do not recreate unrelated monitoring services.
6. Verify readiness, expected receiver flag/bind, existing and new targets/rules, Grafana datasource and fresh remote-write. Recheck guard counters. A healthy rules page is not an alert-firing or delivery test.

## Git-controlled application/NodePort rollback — deployment-impacting

Select a known-good immutable application digest and source revision from reviewed Git history; prepare a config PR with explicit rollback reason/metadata required by trusted policy. Do not assume the acceptance-time A/B references are always the desired recovery target. Let trusted policy validate registry digest, environment/application restrictions and freshness, then an authorized maintainer merges. Observe Argo reconciliation and endpoints/telemetry. The demonstrated rollback affected development while production stayed on release A; it does not establish zero downtime.

To revert NodePorts, prepare a config PR setting selected service types to `ClusterIP` and **remove** their nodePort fields (schema prohibits nodePort with ClusterIP), or review a targeted revert of PR #27. Retain ingress and image references. Merge through policy, then verify Argo revision and actual service type. Direct URLs will cease working; existing Traefik host routes are a separate path. Keep firewall protection until the exposure change is confirmed. Use [hard refresh](operations.md#temporary-project-nodeport-troubleshooting) only when stale repository observation is diagnosed.

## Firewall and Floci recovery

Use [dedicated firewall recovery](runbooks/firewall-recovery.md); do not flush global rulesets or restart Docker/k3s simply to test dependency ordering.

For a Floci port conflict, inspect current listeners and Docker published bindings without dumping environment/secrets. Confirm Traefik HTTP uses 80, cAdvisor uses 8080 and approved Floci host mapping is `8081:80`, while API 4566 and data/socket/range mappings remain intact. Inspect the existing backup before editing; its name is not recorded. A later approved Compose change/recreation is service-impacting. Preserve emulator data, Terraform backend identity and API endpoint, validate the selected Compose configuration, recreate only the intended service using its actual live name (not exported here), then check Floci API and emulated ALB health separately from Traefik. Do not change Terraform-managed emulator resources ad hoc to fix host publishing. No such recovery was executed here.

## Other host/history preservation

Athena migration restored telemetry from VM100 to VM102; VM100/disk were later removed, while historical archives remained on Storage. Old Apollo `/root/olympus-v1-backup/` and tarball, Hestia LXC and old Athena K3s/Docker/Portainer recovery references remain historical; inventory actual existence before relying on them. See [migration report](history/athena-migration-report.md) and [rebuild history](history/rebuild-history.md). The September baseline is not a current Hermes recovery image.

```mermaid
flowchart TB
    Plan["Planned and untested recovery"] --> Select["Select current QEMU backup<br/>exclude LXC101"]
    Select --> Isolate["Restore unused VM ID<br/>isolated network and identities"]
    Isolate --> DB["Validate SQLite + token + server configuration"]
    DB --> Cluster["Verify shared k3s and intended retained resources<br/>project restoration is conditional"]
    Cluster --> Telemetry["Verify shared host/Docker telemetry and firewalls"]
    Telemetry --> Cutover["Fence original; reconnect only after validation"]
    Limits["Local Apollo backups only<br/>no independent integrity or full restore verification"] -.-> Select
```
