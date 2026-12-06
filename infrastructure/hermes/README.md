# Hermes infrastructure

The operator supplied sanitized [Netplan](01-hermes.yaml), Alloy config, and systemd unit output on 2026-12-06. The unit confirms `Restart=always`, a 100 ms restart delay, and persistent Alloy state at `/var/lib/alloy/data`. Its Description line was truncated in the terminal capture; the unit file in this directory is an audit snapshot and is not installable. The operator reports installing the [systemd ordering drop-in](alloy/override.conf.example), switching Alloy's Loki endpoint to Athena's private bridge address, and restarting the service. The service is active and Loki `/ready` returned HTTP 200 afterward. `/etc/default/alloy` was not supplied, so the Tailscale-bound Alloy HTTP listener still needs boot-order verification. Netplan is a source snapshot and has not been applied or validated here. Hermes is VM 101, Ubuntu 24.04.5, 4 vCPU, 6 GiB RAM, 32 GiB disk, LAN `10.10.10.11`, running single-node K3s `v1.36.4+k3s1`. Floci runs via Docker Compose on-demand, according to the operator.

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

Hermes cAdvisor is `0.60.5`. Host systemd Alloy reads Docker logs and labels them `host="hermes"`. Earlier `logtest` lines reached Loki, and the operator reports Alloy was active after switching to the bridge endpoint. The restart journal shows Loki rejecting a replayed Codexa entry from November 7 as older than its November 29 acceptance cutoff; fresh post-restart delivery remains to be confirmed. Hermes only runs `codexa` and cAdvisor in Docker; K3s pods run under containerd and are not collected by this Docker source. Alloy's HTTP interface is configured through `/etc/default/alloy`, which was not exported. The proposed [Olympus dashboard](../../docs/olympus.md) remains a future K3s workload.
