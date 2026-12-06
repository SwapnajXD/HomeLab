# Apollo infrastructure

Apollo owns Proxmox VE, storage, VM networking, routing/NAT, firewalling and guest backups. See the [infrastructure baseline](../../docs/infrastructure.md) and [networking](../../docs/networking.md).

Sanitized operator-supplied snapshots from 2026-12-06 are now present: [VM 101](vm-101.example.conf), [VM 102](vm-102.example.conf), [interfaces](interfaces), and the [vzdump job](vzdump-job.example.cfg). VM examples omit MAC/UUID identifiers and are not drop-in restore configs. The firewall script export is stored as non-executable source text with its [unit](firewall/apollo-firewall.service) and [override](firewall/override.conf); do not execute the source file. Storage configuration and full interfaces.d contents remain unexported.

The old `configs/apollo/101.conf` is **Hestia's retired LXC definition**, not Hermes VM 101; it is preserved with the obsolete network backup in [the V1 archive](../../archive/v1/configs/apollo/). Do not restore it as a Hermes VM configuration.

Future sanitized exports belong here: the actual Hermes VM definition, host interfaces, storage configuration and firewall service/script. Preserve credential files outside Git.

## Latest operator report

Apollo remains a standalone Proxmox host with no physical HA. See the [current hardware/version inventory](../../docs/infrastructure.md) and [power-loss investigation](../../docs/history/apollo-power-loss-2026-09.md). The GPU was reseated after a VGA debug LED/no-display incident; the host is currently running, but repeated unclean shutdowns and SATA backup-disk SMART findings leave power reliability unresolved. The GPU link remains Gen1 x16. `pveversion -v` and `uname -r` output supplied 2026-12-06 is recorded in the infrastructure inventory.

Current guests are Hermes VM 101 and Athena VM 102. VM 100 and its disk were removed after Athena migration validation; historical VM100 backup archives remain on Storage.
