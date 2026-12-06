# Olympus HomeLab V2

A single-host virtualization and platform-engineering lab built to practice Linux operations, observability, Kubernetes, incident response, and recovery.

## Architecture

```text
Artemis — management workstation (SSH, Git, kubectl)
                         │ Tailscale
Apollo — Proxmox VE host, storage, routing and VM networking
                         │ private bridge: 10.10.10.0/24
           ┌─────────────┴──────────────┐
Athena — telemetry VM             Hermes — K3s VM
Prometheus, Grafana, Loki          single-node K3s, Floci
Alloy, exporters, Glances          Docker telemetry agents
```

| Host | Role | Recorded allocation/state |
|---|---|---|
| Apollo | Proxmox VE, VM storage, routing/NAT, backups | Ryzen 7 3700X, 16 GiB RAM; Proxmox VE 9.2.0, kernel `7.0.14-19-pve` (operator output, 2026-12-06) |
| Athena (VM 102) | Metrics, dashboards and logs | Ubuntu 24.04.5; 2 vCPU, 2 GiB RAM, 32 GiB virtual disk; guest root LV expanded to 30 GiB |
| Hermes (VM 101) | Kubernetes lab and on-demand Floci | Ubuntu 24.04.5; 4 vCPU, 6 GiB RAM, 32 GiB disk; single-node K3s `v1.36.4+k3s1` |
| Artemis | Remote management | SSH, Git and `kubectl` over Tailscale |

## Engineering work

- Separated the Proxmox host, observability services and Kubernetes experiments into distinct systems.
- Built Prometheus metrics and Loki log paths for the hosts and Docker workloads; Hermes Docker logs are queried from Athena.
- Recovered Athena after its root logical volume filled: expanded the guest filesystem online, then verified telemetry services and Prometheus targets.
- Investigated repeated unclean Apollo shutdowns and recorded disk-health baselines rather than claiming a confirmed root cause.
- Preserved sanitized configuration snapshots and operational evidence alongside historical records.

## Current limitations

- The lab is a single physical host; Apollo power reliability is unresolved, and the SATA backup disk has concerning SMART attributes.
- Local post-repair VM 101/102 backups exist and passed `zstd -t`; there is no confirmed off-host copy or restore test.
- K3s is a single-node learning cluster with no persistent application workload. Kubernetes/containerd workload logs are not yet collected.
- Hermes host and Docker metrics/logs are collected; this does not imply Kubernetes-level telemetry.
- Grafana dashboards/data sources are not exported. The Proxmox exporter credential is deliberately excluded from Git and requires rotation/provisioning outside the repository.
- Terraform, Ansible, CI/CD, Helm and GitOps are future work; archived Terraform examples are not current provisioning.

These are documented operator-supplied observations, not a continuous monitoring guarantee or independent certification.

## Start here

- [Architecture](docs/architecture.md)
- [Infrastructure inventory](docs/infrastructure.md)
- [Networking and access](docs/networking.md)
- [Kubernetes lab](docs/kubernetes.md)
- [Observability](docs/observability.md)
- [Operations](docs/operations.md)
- [Backup and recovery](docs/disaster-recovery.md)
- [Roadmap](docs/roadmap.md)
- [Resume-safe claims](docs/resume-claims.md)
- [Incident records](docs/history/)
- [Configuration snapshots and gaps](docs/configuration-exports.md)
- [Contribution and validation](CONTRIBUTING.md)

## Repository layout

```text
docs/                  Current guides and dated evidence
diagrams/              Current architecture and flow diagrams
infrastructure/        Sanitized host configuration snapshots
docker/telemetry/      Sanitized Athena telemetry configuration
kubernetes/            Workload configuration workspace (no active app yet)
scripts/               Local validation and operational helpers
archive/               Retired V1 material; not deployable
```

Historical material is retained to show decisions and lessons. It is labeled as historical and must not be replayed as current configuration. See [retired services](docs/history/retired-services.md) and [archive guidance](archive/v1/README.md).

Licensed under the [MIT License](LICENSE).
