# Olympus HomeLab

Permanent Proxmox infrastructure for learning, experimentation and testing. Apollo hosts Hermes and Athena in one physical failure domain; Artemis provides administration.

| System | Responsibility | Recorded allocation |
|---|---|---|
| Apollo | Proxmox virtualization, storage, networking and local backups | Ryzen 7 3700X, 16 GiB RAM |
| Hermes VM101 | k3s, Argo CD, Traefik, Docker, persistent Floci, native Alloy and Floci observer | Ubuntu 24.04.5, 4 vCPU, 6144 MB RAM, 32 GB disk |
| Athena VM102 | Central Prometheus, Grafana, Loki, Alloy and supporting observability services | Ubuntu 24.04.5, 2 vCPU, 2048 MB RAM, 32 GB disk |
| Artemis | Administrative workstation and trusted local project controller | Arch Linux, fish |

Latest project closeout evidence is **December 20, 2026**. These are recorded responsibilities and allocations, not a current health check. [Canonical lifecycle status](docs/STATUS.md) separates permanent shared services, persistent project integrations, retained/retired workloads and unverified operation.

The Kubernetes GitOps Deployment Platform completed implementation and acceptance, then retired its temporary workloads on December 13. Shared k3s/Argo CD/Traefik and monitoring, empty project namespaces and a historical dashboard were retained. Subsequent end-to-end redeployment remains unverified; public showcase finalized at `79a10f8`.

The AWS Infrastructure & CI/CD Platform completed its Floci scope, finalized at `27387d6`. Persistent Floci supervision and monitoring were retained, with its project application restored to Release A. It was not fully torn down and is not a permanent HomeLab application. Real AWS deployment remains deferred. The [AWS platform repository](https://github.com/SwapnajXD/aws-iac-platform) and [GitOps showcase](https://github.com/SwapnajXD/gitops-deploy-platform) are public; private operational evidence remains excluded.

## Start here

- [Architecture](docs/architecture.md), [host inventory](docs/infrastructure.md) and [networking](docs/networking.md)
- [Lifecycle and evidence](docs/STATUS.md), [project boundaries and source links](docs/project-validation.md)
- [Shared Kubernetes](docs/kubernetes.md), [persistent Floci](docs/services/floci.md), [native Alloy](docs/services/alloy.md)
- [Observability](docs/observability.md), [security and restricted Android access](docs/security.md)
- [Configuration inventory](docs/configuration-exports.md), [operations](docs/operations.md), [troubleshooting](docs/runbooks/observability-troubleshooting.md)
- [Backup and recovery](docs/disaster-recovery.md), [firewall recovery](docs/runbooks/firewall-recovery.md)
- [Roadmap](docs/roadmap.md), [changelog](docs/CHANGELOG.md), [incident history](docs/history/), [claims](docs/resume-claims.md)
- [Contribution and local validation](CONTRIBUTING.md)

## Operational limits

One physical host and one Kubernetes node provide no node-level HA. Controlled Floci recovery and December 17 Telegram delivery are historical accepted results, not current availability guarantees. Cold boot/shutdown, full VM/host restoration, off-host protection and sustained capacity remain unverified. See status for scoped limitations, including catalog-maintenance timing and log/event gaps.

## Repository boundaries

`docs/` and `diagrams/` describe shared infrastructure and dated project attachments. `infrastructure/` and `docker/telemetry/` contain sanitized historical snapshots, not a current rebuild bundle. `kubernetes/` and `terraform/` point to independent project authority; `scripts/` contains existing local helpers. `archive/` and dated incidents preserve retired systems and prior evidence.

Project code, CI/CD, release identities, desired state and detailed acceptance belong in their project repositories. Public guides use logical host names; private endpoint inventories, policy/device identities, credentials, profiles, state and recovery evidence stay outside Git. Existing historical artifacts have separate publication limits; this reconciliation does not sanitize Git history.

Licensed under the [MIT License](LICENSE).
