# Olympus HomeLab

A Proxmox-based HomeLab for Linux operations, Kubernetes GitOps, observability and AWS-compatible infrastructure development. Apollo hosts Hermes and Athena in one physical failure domain; Artemis provides remote administration.

| System | Role | Recorded allocation |
|---|---|---|
| Apollo | Proxmox virtualization, routing, VM lifecycle and local backups | Ryzen 7 3700X, 16 GiB RAM |
| Hermes (VM 101) | Single-node k3s, Argo CD, GitOps demo, DeployLab, native Alloy, Docker Floci | Ubuntu 24.04.5, 4 vCPU, 6144 MB RAM, 32 GB disk |
| Athena (VM 102) | Central Prometheus, Grafana and Loki with existing exporters/agents | Ubuntu 24.04.5, 2 vCPU, 2048 MB RAM, 32 GB disk |
| Artemis | Administrative workstation | Arch Linux, fish; SSH, GitHub, development, Terraform validation, Tailscale browser access |

The Kubernetes GitOps & Deployment Platform is functionally complete within its accepted scope: protected promotion PRs, immutable images, Argo CD dev/prod deployment, controlled rollback, DeployLab integration, metrics, structured logs and four guarded direct NodePorts. Floci has functional emulator acceptance with remaining drift; real AWS runtime deployment remains separate and incomplete. These are dated acceptance records, not a live availability guarantee.

## Start here

- [Architecture and Mermaid topology](docs/architecture.md)
- [Infrastructure inventory](docs/infrastructure.md)
- [Network, access URLs and centralized port inventory](docs/networking.md)
- [Kubernetes, GitOps workflow and workloads](docs/kubernetes.md)
- [Observability, alerts and dashboards](docs/observability.md)
- [Native Alloy, observer authentication and renewal](docs/services/alloy.md)
- [Floci and AWS platform integration](docs/services/floci.md)
- [Security and firewall boundaries](docs/security.md)
- [Configuration paths, permissions and dependencies](docs/configuration-exports.md)
- [Operations and endpoint checks](docs/operations.md)
- [Observability troubleshooting](docs/runbooks/observability-troubleshooting.md)
- [Backup and recovery](docs/disaster-recovery.md)
- [Acceptance status, evidence and discrepancies](docs/STATUS.md)
- [Documentation changelog](docs/CHANGELOG.md), [roadmap](docs/roadmap.md), [incident history](docs/history/), [resume claims](docs/resume-claims.md)
- [Contribution and validation](CONTRIBUTING.md)

## Operational limits

One physical host and one Kubernetes node provide no node-level HA. NetworkPolicy is disabled. There is no zero-downtime guarantee, off-host backup, independently verified backup integrity or full VM restore test. Firewall/Alloy cold boot and alert firing/notification delivery remain untested; kube-state-metrics is deferred. Apollo power/storage reliability concerns remain in the incident history. Configured controls are not security certification.

## Repository layout

```text
docs/                  Current guides, runbooks, status and dated history
diagrams/              Mermaid sources mirrored in the current guides
infrastructure/        Host guides and sanitized historical config snapshots
docker/telemetry/      Sanitized Athena snapshots; review dates before reuse
kubernetes/            Pointer to authoritative external GitOps configuration
terraform/             Pointer to the separate AWS automation platform
scripts/               Existing local validation and operational helpers
archive/               Retired V1 material; not a current deployment source
```

Actual workload desired state belongs in `SwapnajXD/gitops-platform-config`, application code/CI in `SwapnajXD/gitops-platform-app` and `SwapnajXD/DeployLab`, Argo bootstrap in `SwapnajXD/gitops-platform-infra`, and AWS automation in the sibling `aws-iac-platform` project. This repository documents their HomeLab integration without duplicating deployable sources.

Historical material, including Hestia and removed Athena VM100, is retained. See [retired services](docs/history/retired-services.md) and [archive guidance](archive/v1/README.md). Existing unrelated service documentation is preserved.

Licensed under the [MIT License](LICENSE).
