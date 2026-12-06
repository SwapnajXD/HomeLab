# V2 infrastructure and IaC

Current state follows the [operator-supplied post-migration report](history/athena-migration-report.md), incorporated 2026-10-09 without live inspection. The exact migration date is not supplied.

| Resource | Apollo | Athena | Hermes |
|---|---|---|---|
| Identity | Standalone physical host | VM 102 | VM 101 |
| Platform | Proxmox VE / Debian 13 | Ubuntu Server 24.04.5 LTS | Ubuntu 24.04.5 |
| Kernel | `7.0.14-19-pve` (2026-12-06) | Not supplied | Not supplied |
| CPU | Ryzen 7 3700X, 8 cores / 16 threads | 2 vCPU | 4 vCPU |
| RAM | 16 GiB DDR4-3200 | 2 GiB | 6 GiB |
| Storage | ~238.5 GB NVMe + ~232.9 GB SATA | 32 GiB virtual disk; guest root LV expanded to 30 GiB | 32 GiB virtual disk |
| Internal IP | `10.10.10.1` | `10.10.10.10` | `10.10.10.11` |

VM 100 (Ubuntu 20.04) was retired and its disk deleted after Athena's telemetry configuration and Prometheus/Grafana/Loki data were migrated and verified on VM 102. Apollo's `qm config` output confirms VM102's 2 vCPU / 2 GiB / 32 GiB virtual disk and VM101's 4 vCPU / 6 GiB / 32 GiB virtual disk (2026-12-06). Athena's guest root LV initially used 15 GiB of its 30 GiB partition; it was expanded online to 30 GiB on 2026-12-06. Do not confuse guest filesystem/LV size with virtual disk size.

## Apollo hardware and versions

MSI X570-A PRO motherboard, MSI GTX 1660 SUPER 6 GB, Cooler Master MWE 750 White 230V V2 (`MPE-7501-ACABW-IN`) PSU, BIOS `E7C37AMS.HA0` dated 2020-09-07. The Ryzen CPU has no integrated graphics. The SATA backup device was identified by `lsblk` as Seagate `ST3250318AS` (Barracuda 7200.12, 250 GB HDD); operator-supplied December SMART results are concerning. NVMe reports 1,510 unsafe shutdowns. Apollo is currently running, but the unclean-shutdown/power-delivery issue is unresolved. See the [power-loss investigation](history/apollo-power-loss-2026-09.md) for SMART baselines, GPU reseating, Gen1 x16 link negotiation, and follow-up actions.

Apollo `pveversion -v` output supplied on 2026-12-06 reports Proxmox VE `9.2.0`, `pve-manager 9.2.20`, `pve-qemu-kvm 11.0.3-3`, `qemu-server 9.2.8`, Ceph `19.2.6-pve4` and ZFS `2.4.4-pve1`; `uname -r` reports `7.0.14-19-pve`. Earlier records listed VE `9.2.2` and kernel `7.0.2-6-pve`; those are historical and superseded by this host output. `9.2.2` also appears as a component package version, not the Proxmox VE version.

Storage IDs are `local`, `local-lvm` and `Storage`; `Storage` is mounted at `/mnt/pve/Storage`. The December 6 inventory includes successful local snapshot backup jobs for VMs 101 and 102, plus six VM100 QEMU archives and three old LXC101 archives. Their presence does not establish restore success or off-host protection. VM 100's disk was removed. Apollo is not a Proxmox cluster and remains a single physical point of failure.

## Reproducibility

Current host exports remain pending. Terraform, Ansible and CI/CD provisioning are planned; archived configurations cannot reproduce the current hosts. Request sanitized VM 101 and VM 102 definitions, interfaces, storage and firewall configuration when exporting the live baseline.

Hermes runs K3s and deliberately retains Docker Compose for Floci. Its last recorded Q35/VirtIO/guest-agent and disk-expansion details remain in the [September rebuild history](history/rebuild-history.md). Hestia CT 101 is retired; its archived definition is not Hermes VM 101. See [recovery](disaster-recovery.md) for the post-migration backup gap.
