# Infrastructure inventory

Snapshot values below combine checked-in sanitized records, sibling-project source configuration, and dated acceptance records. They are not live inventory or continuous monitoring. See host-specific pages for ownership and details.

| System | Role | Address / identifier | Recorded configuration |
|---|---|---|---|
| Apollo | Proxmox virtualization host; VM lifecycle, resources, local backups | Proxmox node `apollo` | Ryzen 7 3700X, 16 GiB RAM; Proxmox VE 9.2.0 / pve-manager 9.2.20 and kernel `7.0.14-19-pve` in 2026-12-06 operator output |
| Athena | Central observability VM | VM 102; LAN `10.10.10.10`; Tailscale `100.93.224.83` | Ubuntu 24.04.5; 2 vCPU, 2048 MB, 32 GB disk; Prometheus, Grafana, Loki |
| Hermes | Shared k3s/Argo CD/Docker experimentation VM; Floci installed but stopped | VM 101; LAN `10.10.10.11`; Tailscale `100.91.200.31`; `ssh ops@hermes` | Ubuntu 24.04.5; 4 vCPU, 6144 MB, 32 GB disk; k3s single node; about 5.79 GiB allocatable |
| Artemis | Administrative workstation, not a server | Tailscale browser/SSH access | Arch Linux, fish; GitHub, Terraform validation, application development, SSH and browser access |
| Hestia | Retired LXC host/service (former CT 101) | See retained incident and retired-service records | Retired in September rebuild; ID 101 now belongs to Hermes QEMU; all historical records preserved |

Apollo's private bridge is `10.10.10.1/24`. Host versions and hardware observations above are from historical operator output. Older records describe Apollo storage reliability concerns; see [power-loss investigation](history/apollo-power-loss-2026-09.md).

## Resource lifecycle boundary

The permanent inventory is the hosts, VM allocations, shared networking, k3s/Floci experimentation capacity and central observability. Independent GitOps, DeployLab and AWS automation workloads are recorded in the [temporary project inventory](project-validation.md), not as permanent services. GitOps Platform and DeployLab teardown was verified complete on 2026-12-13 from the operator report: project pods, six Applications, three project AppProjects, four NodePorts and project RBAC/credentials/renewal timers/Hermes firewall rules were removed. Empty project namespaces and the interview dashboard were retained. k3s, Argo CD, Traefik, Docker and Tailscale remain operational. Original Alloy Docker logging was restored. Athena retains its guarded Prometheus LAN endpoint and original data volume, with remote-write disabled and all eight shared scrape targets healthy. Floci remains installed but stopped; AWS project lifecycle is separate. Observed Hermes RAM usage decreased from 3154 MiB to 2921 MiB (233 MiB), not a guaranteed capacity gain. No live infrastructure was changed by this documentation update. The 5.79 GiB allocatable value and project acceptance measurements remain dated observations, not permanent project reservations.

## Apollo VM topology and backups

| Guest | VM ID | vCPU | RAM | Disk | Notes |
|---|---:|---:|---:|---:|---|
| Hermes | 101 | 4 | 6144 MB | 32 GB | QEMU VM; QEMU guest agent enabled in sanitized config, runtime not independently verified |
| Athena | 102 | 2 | 2048 MB | 32 GB | QEMU VM; guest root LV expanded to 30 GiB after disk incident |

Checked-in sanitized definitions under [`infrastructure/apollo`](../infrastructure/apollo/) show Hermes `local-lvm` disk, bridge `vmbr0`, onboot, and startup delay. Athena's snapshot includes its original installation ISO reference. Do not use sanitized `.example.conf` snapshots as restore definitions. No additional live VM inspection was performed for this documentation update.

The inspected Proxmox job selects all guests monthly, snapshot mode, Zstandard compression, destination storage `Storage`. `Storage` is mounted at `/mnt/pve/Storage` and resides on a separate physical disk identified as `sda` with ext4. It remains attached to Apollo, so it is not off-host or off-site protection. Observed current Hermes QEMU backup history: 2026-10-01 (~5.14 GB), 2026-11-01 (~6.2 GB), and 2026-12-06 (~6.3 GB). July–September records for ID 101 were LXC backups and are not backups of current Hermes QEMU. Backup integrity has not been independently verified for these records and no full VM restore has been performed. No backup schedule change or backup execution occurred during this documentation work.

## Source material

- Apollo sanitized VM and backup-job snapshots: [`infrastructure/apollo`](../infrastructure/apollo/README.md).
- Athena compose and telemetry config: [`docker/telemetry`](../docker/telemetry/README.md).
- Hermes sanitized Netplan/Alloy snapshots: [`infrastructure/hermes`](../infrastructure/hermes/README.md).
- K3s/GitOps and workloads: [Kubernetes guide](kubernetes.md).
- Service ownership, permissions, dependencies and reloads: [configuration inventory](configuration-exports.md).
- Backup and isolated restoration: [disaster recovery](disaster-recovery.md).

Some system files and live host state are not checked into this repository. The inventory explicitly marks evidence source and verification status; it is not a deployable configuration bundle.

## Preserved hardware and capacity observations

Apollo storage was about 238.5 GB NVMe and 232.9 GB SATA. Historical operator output reported 1,510 NVMe unsafe shutdowns across 3,259 power cycles with no media errors. Seagate ST3250318AS SATA reported 22 reallocated sectors, attribute 187 raw 62,732/normalized 1, and 401 CRC errors despite SMART overall PASSED. The GTX 1660 SUPER negotiated PCIe Gen1 x16; this remains a recorded anomaly, not proof of GPU failure. Repeated unclean-shutdown cause remains unknown.

Earlier output reported qemu-server 9.2.8; references to Proxmox 9.2.2 were component-version confusion superseded by the December inventory. A sampled 8.7 GiB available RAM is historical, not guaranteed headroom. Allocated guest memory totals 8 GiB and configured vCPU totals six; do not infer sustained spare capacity from one sample. Historical VM100 archives remain distinct from removed VM100/disk and current guests.
