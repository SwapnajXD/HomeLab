# Hermes infrastructure

## Shared infrastructure and temporary validation (December 13, 2026)

Hermes is the shared Kubernetes/Docker experimentation and on-demand AWS emulation server: VM 101, Ubuntu 24.04.5, four vCPU, 6144 MB RAM, 32 GB disk; LAN `10.10.10.11`, Tailscale `100.91.200.31`, SSH `ssh ops@hermes`. Acceptance k3s version `v1.36.4+k3s1`; about 5.79 GiB allocatable memory. Temporary project acceptance recorded Argo CD v3.6.4, GitOps demo and DeployLab dev/prod, extending native Alloy 1.19.2 with Kubernetes telemetry. The shared native collector and host/Docker telemetry are infrastructure; the project workloads, observer and telemetry additions are temporary resources. **GitOps Platform and DeployLab teardown was verified complete on 2026-12-13.** Six project pods, six Applications, three project AppProjects, four NodePorts and project RBAC/credentials/renewal timers/Hermes rules were removed. k3s, Argo CD, Traefik, Docker and Tailscale remain operational; original native Alloy Docker logging was restored. Empty project namespaces remain. Hermes observed RAM usage decreased from 3154 MiB to 2921 MiB (233 MiB), without implying a guaranteed capacity gain. Floci remains installed but stopped; AWS lifecycle is separate. See the [project inventory and lifecycle](../../docs/project-validation.md). SQLite datastore and no application PV/PVC requirement are documented in the [Kubernetes guide](../../docs/kubernetes.md).

Host-specific NodePort firewall files/systemd dependency: [security](../../docs/security.md). Alloy config, observer kubeconfig, renewal script/timer/drop-ins and backup paths: [native Alloy](../../docs/services/alloy.md). Floci Compose/data/socket and port migration: [Floci](../../docs/services/floci.md). Central [configuration inventory](../../docs/configuration-exports.md) records permissions, dependencies and missing exact exports; [operations](../../docs/operations.md) and [recovery](../../docs/disaster-recovery.md) explain administration.

## Historical December 6 snapshots and host layout

The text below describes the earlier baseline, retained to preserve host/network/Docker details. Later Kubernetes workloads/log collection and Alloy startup/renewal configuration supersede its earlier gaps. Checked-in config/unit/drop-in files remain historical snapshots, not current full exports.

The operator supplied sanitized [Netplan](01-hermes.yaml), Alloy config, and systemd unit output on 2026-12-06. The unit confirms `Restart=always`, a 100 ms restart delay, and persistent Alloy state at `/var/lib/alloy/data`. Its Description line was truncated in the terminal capture; the unit file in this directory is an audit snapshot and is not installable. The operator installed the [systemd ordering drop-in](alloy/override.conf.example), switched Alloy's Loki endpoint to Athena's private bridge address, and restarted the service. `systemctl show` confirmed ordering after `tailscaled.service`; the service was active, Loki `/ready` returned HTTP 200, and a Loki query returned 60 Hermes log entries in a recent five-minute window. Netplan is a source snapshot and has not been applied or validated here. Hermes is VM 101, Ubuntu 24.04.5, 4 vCPU, 6 GiB RAM, 32 GiB disk, LAN `10.10.10.11`, running single-node K3s `v1.36.4+k3s1`. Floci runs via Docker Compose on-demand, according to the operator.

This directory holds reviewed/sanitized guest configuration snapshots; workload manifests belong in [kubernetes/](../../kubernetes/). K3s configuration and TLS SAN export remain pending.

## Post-migration layout and telemetry

The [latest operator report](../../docs/history/athena-migration-report.md) retains Hermes VM 101 / `10.10.10.11` / `100.91.200.31` and separates host directories as follows:

```text
~/apps/dashboard/       # Intended Olympus application
~/apps/floci/           # compose/, compose.yml, data/
~/backups/
~/config/
~/k8s/apps/
~/k8s/infrastructure/
~/k8s/namespaces/
~/scripts/start
~/scripts/stop
~/tmp/
```

Floci uses `floci/floci:latest` with ports `4566`, `6379–6399` and `7001–7099`. Its data directory contains Resource Explorer view/index/setup JSON and generated TLS certificate/key/metadata files; these remain host-local. Docker Compose remains intentional alongside K3s.

Hermes cAdvisor is `0.60.5`. Host systemd Alloy reads Docker logs and labels them `host="hermes"`. Fresh post-restart delivery was verified by querying Loki; an older replayed Codexa entry from November 7 was rejected by Loki's November 29 acceptance cutoff. Hermes only runs `codexa` and cAdvisor in Docker; K3s pods run under containerd and are not collected by this Docker source. Alloy's HTTP interface is configured through `/etc/default/alloy`, which was not exported. The proposed [Olympus dashboard](../../docs/olympus.md) remains a future K3s workload.
