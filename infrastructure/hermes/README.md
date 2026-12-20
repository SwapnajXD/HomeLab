# Hermes infrastructure

Hermes is VM101, the shared Kubernetes/Docker experimentation server. Recorded allocation remains Ubuntu 24.04.5, four vCPU, 6144 MB RAM and 32 GB disk. Latest project closeout evidence is December 20, 2026; no current host health or capacity was measured here.

## Retained responsibilities

Hermes retains k3s/SQLite, Argo CD, Traefik, Docker, Tailscale, native Alloy and host/Docker exporters. Historical versions include k3s `v1.36.4+k3s1`, Argo CD v3.6.4, Alloy 1.19.2 and Hermes cAdvisor 0.60.5; these are dated observations, not a current version inventory.

Persistent Floci and its native observer were retained at AWS closeout. `floci-persistent.service` owns lifecycle, Docker restart is `no`, and accepted recovery preserves the same container, persistent data, read-only catalog, bindings and network identity. The observer has a source-restricted private endpoint for Athena, a persistent sanitized log spool and additive existing-Alloy forwarding. Do not use Compose recreation as ordinary recovery.

Kubernetes GitOps/DeployLab workloads and project access/observer integration were retired December 13; shared cluster services, empty project namespaces and a historical dashboard remain. The later retained Floci dev application restored to Release A is a separate project workload, not a permanent HomeLab application. Subsequent GitOps redeployment is unverified.

## Snapshots and operational authority

The checked-in [Netplan](01-hermes.yaml), [Alloy config](alloy/config.alloy), [unit snapshot](alloy/alloy.service.snapshot) and [ordering example](alloy/override.conf.example) are historical December 6 material. The captured unit is truncated and not installable. These files omit later changes and were not modified or applied. Their network values and old Docker inventory must not be treated as current public endpoint guidance.

Exact effective units/drop-ins, Floci mounts/catalog/profile, process ownership, bind addresses and current directory layout belong in private inventory. Earlier on-demand Floci, Docker-only service counts and failed-Alloy observations remain historical, not final lifecycle status.

See [canonical status](../../docs/STATUS.md), [Floci](../../docs/services/floci.md), [native Alloy](../../docs/services/alloy.md), [configuration inventory](../../docs/configuration-exports.md), [security](../../docs/security.md) and [recovery](../../docs/disaster-recovery.md). Olympus remains a [future candidate](../../docs/olympus.md), not an accepted deployment.
