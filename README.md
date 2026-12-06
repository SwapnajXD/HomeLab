# Olympus HomeLab V2

A Proxmox-based Cloud/DevOps learning platform with separate infrastructure, observability, Kubernetes and management systems.

**Documentation synchronized: 2026-12-06** from the operator's post-migration report, September Apollo incident, and read-only host output supplied for the pre-flight audit. Athena runs as VM 102; VM 100 was deleted after migration validation. Current host observations are dated snapshots, not uptime guarantees.

```text
Artemis — Tailscale / SSH / kubectl / Git
                    |
             Apollo — Proxmox VE
             routing / NAT / storage
                    |
             10.10.10.0/24
          +---------+---------+
          |                   |
     Athena (VM 102)     Hermes (VM 101)
     Observability      Single-node K3s
```

| System | Current role and baseline |
|---|---|
| Apollo | Proxmox VE / Debian 13 (reported version details in the infrastructure guide), Ryzen 7 3700X, 16 GiB RAM; Wi-Fi WAN and private VM bridge |
| Athena | VM 102, Ubuntu 24.04.5; 2 vCPU, 2 GiB RAM, 32 GiB virtual disk; Docker Compose telemetry |
| Hermes | Ubuntu 24.04.5; 4 vCPU, 6 GiB RAM (increased from 4 GiB), 32 GiB disk; K3s `v1.36.4+k3s1`, Ready; Floci on-demand via Docker Compose |
| Artemis | Management workstation; working Kubernetes API access over Tailscale |

Athena runs Prometheus, Grafana, Loki, Alloy, Node Exporter, cAdvisor, Proxmox Exporter and Glances. Hestia is retired; Athena's old K3s, Portainer and Floci deployments were removed. Historical source remains in the repository.

Start with the [post-migration report](docs/history/athena-migration-report.md), [earlier rebuild history](docs/history/rebuild-history.md), [V2 architecture](docs/architecture.md) and [roadmap](docs/roadmap.md).

## Documentation

See the [V2 diagram index](diagrams/README.md) for architecture, networking, metrics, logging, alerting and recovery diagrams.

- [Infrastructure](docs/infrastructure.md) and [networking](docs/networking.md)
- [Kubernetes](docs/kubernetes.md) and [observability](docs/observability.md)
- [Operations](docs/operations.md) and [backup/recovery](docs/disaster-recovery.md)
- [Changelog](docs/history/changelog.md), [project timeline](docs/history/project-timeline.md) and [historical incidents](docs/history/postmortems.md)
- [Retired services](docs/history/retired-services.md) and [pre-V2 roadmap](docs/history/v1/roadmap-pre-v2.md)

Current guides live in `docs/`, with dated records in `docs/history/` and obsolete V1 guides in `docs/history/v1/`. Deployment snapshots in `archive/v1/` are historical; current host configuration exports are still needed before the repository can reproduce the live V2 stack.

## Validation and recovery

The post-migration report records preserved Prometheus, Grafana and Loki data. On 2026-12-06, after expanding Athena's root LV to 30 GiB, Prometheus, Grafana and Loki were reported Up for 24 minutes, and Prometheus returned eight `up` series with value `1`, including the `probes` job. This is a sampled status, not an uptime guarantee. Hermes remains a Ready single-node K3s cluster; cAdvisor `0.60.5` and host Alloy provide Docker telemetry.

Apollo Storage contains local post-repair snapshot backups for VM 101 and VM 102 created on 2026-12-06, each about 5.9 GB. All seven checked archives pass `zstd -t`; this confirms compression integrity only, not restore or boot behavior. An off-host copy is not yet established. Six VM 100 backups and three LXC 101 archives also remain on Storage. The old VM 100 disk was removed after verification. See [recovery](docs/disaster-recovery.md); do not treat backups as tested recovery. Apollo is running, but its hard-stop/power-loss issue remains unresolved: the operator reports 1,510 NVMe unsafe shutdowns, concerning SATA SMART attributes on the backup disk, and filesystem/journal recovery after an abrupt stop. The GPU still negotiates Gen1 x16. See the [Apollo hardware incident](docs/history/apollo-power-loss-2026-09.md).

Current focus: export the live configurations needed to reproduce the stack, then deploy a real application on Hermes K3s. The [Olympus infrastructure dashboard](docs/olympus.md) is a candidate; D2Bus, additional nodes and Oracle as a possible worker remain later work. Backup automation, off-host copies, and Kubernetes-level telemetry remain outstanding. Local post-repair backups exist; restore not yet tested.

## Repository

See [contribution and validation instructions](CONTRIBUTING.md) for local checks and CI, and [configuration export requirements](docs/configuration-exports.md) for the remaining reproducibility work.

See the [reorganization record](docs/history/repository-reorganization.md) for the path map, configuration gaps and verification results.

```text
HomeLab/
├── README.md
├── LICENSE
├── docs/                  # Current guides and one canonical roadmap
│   └── history/           # Rebuild and incident records; v1/ for older guides
├── diagrams/              # Current Mermaid sources
├── infrastructure/        # Apollo, Athena and Hermes configuration locations
├── kubernetes/            # Prepared manifest directories; no workloads yet
├── docker/telemetry/      # Awaiting the current Athena Compose export
├── terraform/             # Future active provisioning
├── scripts/               # Health check and telemetry restart helpers
├── screenshots/historical/
└── archive/               # V1 deployments, data and superseded documentation
```

The old Apollo `101.conf` belongs to Hestia, and the old telemetry Compose uses Promtail. Both are archived. The active infrastructure directories document missing exports; no replacement configuration is claimed to have been fetched or deployed. The previous dashboard JSON remains locally preserved and ignored under `archive/v1/data/`.

Licensed under the [MIT License](LICENSE).
