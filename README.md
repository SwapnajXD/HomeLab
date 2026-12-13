# Olympus HomeLab

Permanent Proxmox-based infrastructure for learning, experimentation and testing. Apollo hosts Hermes and Athena in one physical failure domain; Artemis provides remote administration.

| System | Role | Recorded allocation |
|---|---|---|
| Apollo | Proxmox virtualization, routing, VM lifecycle and local backups | Ryzen 7 3700X, 16 GiB RAM |
| Hermes (VM 101) | Shared k3s/Argo CD/Docker capacity, native Alloy; Floci installed but stopped | Ubuntu 24.04.5, 4 vCPU, 6144 MB RAM, 32 GB disk |
| Athena (VM 102) | Central Prometheus, Grafana and Loki with existing exporters/agents | Ubuntu 24.04.5, 2 vCPU, 2048 MB RAM, 32 GB disk |
| Artemis | Administrative workstation | Arch Linux, fish; SSH, GitHub, development, Terraform validation, Tailscale browser access |

The Kubernetes GitOps Platform, DeployLab and AWS Infrastructure Automation Platform are independent projects temporarily validated on HomeLab resources. Their [temporary environments and acceptance evidence](docs/project-validation.md) are separate from permanent infrastructure. **GitOps Platform and DeployLab teardown was verified complete on 2026-12-13.** k3s, Argo CD, Traefik, Docker and Tailscale remain operational; empty project namespaces and the Grafana demonstration dashboard were retained. Floci remains installed but stopped; the AWS project lifecycle is separate.

## Start here

- [Architecture and Mermaid topology](docs/architecture.md)
- [Infrastructure inventory](docs/infrastructure.md)
- [Network, access URLs and centralized port inventory](docs/networking.md)
- [Shared Kubernetes infrastructure and temporary GitOps validation record](docs/kubernetes.md)
- [Temporary project environments, historical acceptance and verified teardown](docs/project-validation.md)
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

One physical host and one Kubernetes node provide no node-level HA. Temporary project NetworkPolicy was disabled at acceptance. There is no zero-downtime guarantee, off-host backup, independently verified backup integrity or full VM restore test. Retained infrastructure cold-boot recovery and alert firing/notification delivery remain untested; the project kube-state-metrics integration was deferred. Apollo power/storage reliability concerns remain in the incident history. Configured controls are not security certification.

## Repository layout

```text
docs/                  Current guides, runbooks, status and dated history
diagrams/              Mermaid sources mirrored in the current guides
infrastructure/        Host guides and sanitized historical config snapshots
docker/telemetry/      Sanitized Athena snapshots; review dates before reuse
kubernetes/            Shared Kubernetes and temporary validation documentation pointer
terraform/             Pointer to independent AWS project validation records
scripts/               Existing local validation and operational helpers
archive/               Retired V1 material; not a current deployment source
```

Temporary project workload desired state belongs in `SwapnajXD/gitops-platform-config`, application code/CI in `SwapnajXD/gitops-platform-app` and `SwapnajXD/DeployLab`, Argo bootstrap in `SwapnajXD/gitops-platform-infra`, and AWS automation in the sibling `aws-iac-platform` project. This repository records temporary use of HomeLab resources and operational lessons; independent project acceptance does not make their workloads permanent HomeLab services.

Historical material, including Hestia and removed Athena VM100, is retained. See [retired services](docs/history/retired-services.md) and [archive guidance](archive/v1/README.md). Existing unrelated service documentation is preserved.

Licensed under the [MIT License](LICENSE).
