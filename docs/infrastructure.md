# Infrastructure inventory

This inventory combines dated host output and operator-supplied history. It is a snapshot, not continuous monitoring.

| System | Role | Recorded specification/state |
|---|---|---|
| Apollo | Physical Proxmox VE host | Ryzen 7 3700X, 16 GiB RAM, ~238.5 GB NVMe and ~232.9 GB SATA storage; Proxmox VE 9.2.0, `pve-manager` 9.2.20, kernel `7.0.14-19-pve` (2026-12-06 output) |
| Athena, VM 102 | Observability | Ubuntu 24.04.5; 2 vCPU, 2 GiB RAM, 32 GiB virtual disk; root logical volume expanded to 30 GiB after full-disk incident |
| Hermes, VM 101 | Kubernetes lab and on-demand Floci | Ubuntu 24.04.5; 4 vCPU, 6 GiB RAM, 32 GiB disk; K3s `v1.36.4+k3s1`, single node |
| Artemis | Management workstation | SSH, Git, Tailscale and remote `kubectl` |

## Network addressing

Apollo's private bridge is `10.10.10.1/24`; Athena is `10.10.10.10` and Hermes is `10.10.10.11`. Tailscale addresses and connectivity details are in [networking](networking.md). Identifiers are included in this private-lab documentation for operator use; redact them before public redistribution as appropriate.

## Apollo: versions, storage and reliability

The supplied `pveversion -v` output reported Proxmox VE `9.2.0`, `pve-manager 9.2.20`, `qemu-server 9.2.8`, and kernel `7.0.14-19-pve`. Earlier `9.2.2` text referred to a component package version; prior records of VE `9.2.2` and kernel `7.0.2-6-pve` are superseded.

The `Storage` directory is mounted at `/mnt/pve/Storage`. The December inventory contained six VM100 archives, three retired LXC101 archives, and VM101/102 archives. Local post-repair VM101 and VM102 snapshot backups completed on December 6. All seven archives later passed `zstd -t`; there is no verified off-host copy or restore test.

Apollo currently runs, but reliability remains unresolved. The operator reported 1,510 NVMe unsafe shutdowns across 3,259 power cycles, with no NVMe media errors. The Seagate `ST3250318AS` SATA disk reported 22 reallocated sectors, attribute 187 raw 62,732/normalized 1, and 401 CRC errors, despite overall SMART `PASSED`. This disk contains backups and should not be treated as the only copy. Cause of the repeated unclean shutdowns is undetermined. Details and dated baselines are in the [Apollo incident record](history/apollo-power-loss-2026-09.md).

The GPU was identified as a GTX 1660 SUPER negotiating PCIe Gen1 x16 in supplied output. Treat this as a recorded link anomaly, not a confirmed failure or a current performance benchmark.

## Current sanitized snapshots

Apollo VM definitions, network interface excerpt, backup-job excerpt and firewall source/unit snapshots are under [`infrastructure/apollo`](../infrastructure/apollo/README.md). Athena telemetry configs are under [`docker/telemetry`](../docker/telemetry/README.md). Hermes Netplan and Alloy snapshots are under [`infrastructure/hermes`](../infrastructure/hermes/README.md). These omit secrets and generated identifiers and are not automatically deployable.

Missing reproducibility material includes Apollo storage and remaining network configuration, Grafana provisioning/exported dashboards, Hermes K3s config, and Hermes Floci/exporter run definitions. See [configuration status](configuration-exports.md).

## Resource allocation

Apollo reported 16 GiB RAM, with 8.7 GiB available at the sampled time. VM allocations were Hermes 4 vCPU/6 GiB and Athena 2 vCPU/2 GiB. The sum of configured guest memory is 8 GiB; the sum of configured vCPU is 6. No capacity claim should infer CPU oversubscription or sustained headroom from a single sample.
