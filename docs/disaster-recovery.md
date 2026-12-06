# V2 backup and disaster recovery

The [post-migration report](history/athena-migration-report.md), incorporated 2026-10-09, supersedes the September VM 100 recovery baseline. Exact migration and cleanup dates were not supplied.

## Migration outcome and current recovery state

Athena moved from VM 100 / Ubuntu 20.04 to VM 102 / Ubuntu 24.04. Prometheus, Grafana and Loki data and telemetry configuration were restored and verified. Historical health checks covered Prometheus, Loki, Grafana, cAdvisor, seven scrape targets and fresh Hermes → Loki logs. The 2026-12-06 post-repair Prometheus query returned eight `up` series with value `1`, including `probes`.

After successful migration verification, VM 100 and its disk were deleted. Apollo output supplied on 2026-12-06 shows old VM100 archives still present on `/mnt/pve/Storage`, along with local VM101/VM102 archives. Manual post-repair snapshot backup jobs for VM101 and VM102 completed successfully on 2026-12-06 at 10:45:34 and 10:46:38 IST respectively; each archive is about 5.9 GB. The operator reports that all seven checked archives pass `zstd -t`, including both post-repair archives. This checks compression integrity only; none has been restore-tested. Both new backups were crash-consistent: VM101's guest agent was not running, and VM102 had guest freeze disabled. No off-host copy is established. State accurately as: **local post-repair backups exist and pass compression checks; restore not yet tested**.

## Historical material requiring inventory

The [September rebuild record](history/rebuild-history.md) documented the VM 100 baseline archive `vzdump-qemu-100-2026_09_12-18_35_13.vma.zst`, Hestia's `vzdump-lxc-101-2026_09_01-00_01_38.tar.zst`, Apollo's `/root/olympus-v1-backup/` and tarball, and old Athena-local K3s/Docker/Portainer backups. The migration report does not identify every deleted archive by filename or establish that VM 100-local recovery material was copied to VM 102. Re-inventory these paths before relying on them; do not treat the old Athena archive as a confirmed available backup.

Apollo's SATA storage is on the same physical host and is not an off-box copy. Hestia's former ID 101 now belongs to Hermes VM 101.

## Required recovery work

- Independently verify the new VM101/VM102 archive compression and record results; keep restore testing marked not performed unless the operator chooses it.
- Establish protected off-host copies and record their location/access controls.
- Establish Hermes VM 101 and Kubernetes persistent-data backup scope.
- Include Apollo configuration, infrastructure credentials, required certificates/keys and management recovery material.
- Define schedules, retention, protected off-box copies and recovery objectives.
- Test isolated restores, guest boot, data integrity, telemetry and application behavior; record results and recovery time.

Proxmox backup operations belong on Apollo. Select current guest IDs (Athena 102, Hermes 101), verified storage and an appropriate maintenance window. Zstandard integrity alone does not prove application recovery. No backup or deletion commands were run against the hosts by this documentation update.

## Planned recovery workflow

```mermaid
flowchart TB
    Start["Recovery planning<br/>Confirm current recovery points"] --> Apollo["Recover Apollo host and storage"]
    Apollo --> Network["Verify vmbr0, routing, firewall and Tailscale"]
    Network --> Athena["Recover Athena VM 102"]
    Network --> Hermes["Recover Hermes VM 101"]
    Archive["Local post-repair VM101/102 backups exist<br/>Archive check and off-host copy pending"] -.-> Athena
    HBackup["Hermes backup baseline<br/>Pending"] -.-> Hermes
    Athena --> Telemetry["Verify telemetry data and service health<br/>Eight up series observed Dec 6"]
    Hermes --> K3s["Verify K3s Ready and workload data"]
    Network --> Access["Verify Artemis SSH and API access"]
    Telemetry --> Validate["Record isolated recovery results"]
    K3s --> Validate
    Access --> Validate
    Validate --> Pending["Automate backups, rotation and off-box copies"]
    classDef pending fill:#fff3cd,stroke:#9a6700,color:#24292f;
    class Start,Archive,HBackup,Pending pending;
```
