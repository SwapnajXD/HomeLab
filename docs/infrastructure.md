# Infrastructure inventory

Recorded topology is unchanged. Latest project closeout evidence is December 20, 2026; no live host inspection was performed. [Status](STATUS.md) is authoritative for evidence and lifecycle.

| System | Responsibility | Recorded configuration |
|---|---|---|
| Apollo | Proxmox virtualization, storage, routing/NAT, VM lifecycle and local backups | Ryzen 7 3700X, 16 GiB RAM; December 6 record: Proxmox VE 9.2.0, pve-manager 9.2.20, kernel `7.0.14-19-pve` |
| Hermes VM101 | Shared k3s/Argo CD/Traefik/Docker; persistent Floci, native Alloy and native Floci observer | Ubuntu 24.04.5, 4 vCPU, 6144 MB RAM, 32 GB disk |
| Athena VM102 | Central Prometheus/Grafana/Loki/Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances | Ubuntu 24.04.5, 2 vCPU, 2048 MB RAM, 32 GB disk |
| Artemis | Administration, development and trusted local AWS project controller | Arch Linux, fish; not another HomeLab server |
| Hestia CT101 / Athena VM100 | Retired historical guests | CT101 is not Hermes QEMU VM101; VM100 was removed after migration |

No new hardware, resource allocation, storage capacity or host is inferred from project acceptance. Native observer overhead and past memory samples do not establish current headroom.

## Service disposition

| Scope | Last recorded disposition | Owner / lifecycle |
|---|---|---|
| Apollo networking, virtualization and backups | Retained shared infrastructure | HomeLab / Proxmox and existing host services |
| Hermes k3s, cluster components, Argo CD and Traefik | Retained after December 13 project retirement | Shared platform; current health and effective dependencies unverified |
| Hermes Docker/Tailscale/native Alloy and exporters | Shared infrastructure preserved through project work | HomeLab; exact current runtime inventory needs verification |
| Floci existing container/data/read-only catalog | Persistent runtime retained at December 20 closeout | AWS project; `floci-persistent.service`, Docker restart `no` |
| Native Floci observer, spool, additive Alloy and monitoring guards | Persistent project-specific integrations retained | AWS project; preserve shared collection and access restrictions |
| Athena central telemetry and volumes | Retained; Floci scrape/dashboard/Grafana-rule integration accepted | Shared services with separately owned project attachments |
| GitOps demo/DeployLab Kubernetes workloads and access integration | Retired December 13 | Project source/evidence retained; historical dashboard retained |
| Floci dev DeployLab ASG/application | Release A restored at final acceptance | Retained project workload; not a permanent HomeLab application |
| Olympus, D2Bus, KSM, real AWS | Optional/deferred | No running deployment claimed |

## Backups and host records

Apollo's recorded job selects all guests monthly, snapshot mode with zstd, to a separate local disk on the same physical host. It is not off-host/off-site protection. October, November and December Hermes QEMU archives were recorded; older LXC101 archives are Hestia, not Hermes. Archive existence and historical compression checks do not establish current integrity, application consistency or full restoration.

QEMU guest-agent enablement in a snapshot does not prove runtime freeze behavior. Apollo power/storage concerns and Athena's prior disk exhaustion remain in [incident history](history/). Exact current backup inventory, storage definitions, schedule success and guest-agent runtime require verification. See [recovery](disaster-recovery.md).

Host guides: [Apollo](../infrastructure/apollo/README.md), [Hermes](../infrastructure/hermes/README.md), [Athena](../infrastructure/athena/README.md). Checked-in snapshots remain dated and unchanged; live addresses, identifiers and recovery profiles belong in private inventory. See [configuration inventory](configuration-exports.md).
