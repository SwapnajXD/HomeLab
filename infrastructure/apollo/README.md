# Apollo infrastructure

Apollo owns Proxmox VE, storage, VM networking, routing/NAT, firewalling and guest backups. See the [infrastructure baseline](../../docs/infrastructure.md) and [networking](../../docs/networking.md).

Sanitized operator-supplied snapshots from 2026-12-06 are now present: [VM 101](vm-101.example.conf), [VM 102](vm-102.example.conf), [interfaces](interfaces), and the [vzdump job](vzdump-job.example.cfg). VM examples omit MAC/UUID identifiers and are not drop-in restore configs. The firewall script export is stored as non-executable source text with its [unit](firewall/apollo-firewall.service) and [override](firewall/override.conf); do not execute the source file. Storage configuration and full interfaces.d contents remain unexported.

The old `configs/apollo/101.conf` is **Hestia's retired LXC definition**, not Hermes VM 101; it is preserved with the obsolete network backup in [the V1 archive](../../archive/v1/configs/apollo/). Do not restore it as a Hermes VM configuration.

The sanitized VM, interface and firewall exports above are present; exact storage definitions and remaining host configuration still need an export. Preserve credential files outside Git.

## Dated operator report

Apollo remains a standalone Proxmox host with no physical HA. See the [recorded hardware/version inventory](../../docs/infrastructure.md) and [power-loss investigation](../../docs/history/apollo-power-loss-2026-09.md). The GPU was reseated after a VGA debug LED/no-display incident; the dated report recorded the host running, but repeated unclean shutdowns and SATA backup-disk SMART findings leave power reliability unresolved. The dated report recorded the GPU link at Gen1 x16. `pveversion -v` and `uname -r` output supplied 2026-12-06 is recorded in the infrastructure inventory.

Current guests are Hermes VM 101 and Athena VM 102. VM 100 and its disk were removed after Athena migration validation; historical VM100 backup archives remain on Storage.

## GitOps-project backup and recovery findings

Current topology is Hermes QEMU VM101 (4 cores/6144 MB/32 GB) and Athena VM102 (2 cores/2048 MB/32 GB in the existing sanitized definition). Apollo owns VM lifecycle/resource allocation and local guest backups. Monthly all-guest snapshot/zstd backup targets `Storage`, a separate `sda` ext4 disk on Apollo. This is not off-host/off-site storage. Observed Hermes QEMU archives: Oct 1 (~5.14 GB), Nov 1 (~6.2 GB), Dec 6 2026 (~6.3 GB). Older July–September LXC101 archives are not current Hermes backups.

QEMU agent configuration enabled is not proof of runtime operation. No full restore or independent integrity verification is established. Earlier compression-test reports are retained as dated evidence in [recovery](../../docs/disaster-recovery.md), with the conflict/limits explained. The isolated restore procedure is planned and untested. No backup schedule change, new backup or VM restore occurred during this documentation update.

## December 20 documentation reconciliation

Apollo retains virtualization, storage, networking and local backups; no new hardware, guest allocation or current-health check is inferred. Later persistent Floci/monitoring/access changes are guest responsibilities recorded in [status](../../docs/STATUS.md). Existing snapshot files and incident evidence remain unchanged.
