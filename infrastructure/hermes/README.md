# Hermes infrastructure

The operator supplied sanitized [Netplan](01-hermes.yaml), Alloy config, and systemd unit output on 2026-12-06. The unit confirms `Restart=always`, a 100 ms restart delay, and persistent Alloy state at `/var/lib/alloy/data`. Its Description line was truncated in the terminal capture; the unit file in this directory is an audit snapshot and is not installable. The captured Alloy config pushes to Athena over Tailscale. The bridge endpoint returned HTTP 200 from Hermes and is the proposed destination, but the config change and service restart are not yet applied. `/etc/default/alloy` was not supplied. A proposed systemd ordering drop-in is included but not applied. Netplan is a source snapshot and has not been applied or validated here. Hermes is VM 101, Ubuntu 24.04.5, 4 vCPU, 6 GiB RAM, 32 GiB disk, LAN `10.10.10.11`, running single-node K3s `v1.36.4+k3s1`. Floci runs via Docker Compose on-demand, according to the operator.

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

Hermes cAdvisor is `0.60.5`. Host systemd Alloy reads Docker logs and labels them `host="hermes"`. The operator reports a `logtest` reached Loki within seconds, Loki had no errors in the preceding ten minutes, and Alloy's sent counter was 118. Hermes only runs `codexa` and cAdvisor in Docker; K3s pods run under containerd and are not collected by this Docker source. Alloy's HTTP interface is configured through `/etc/default/alloy`, which was not exported. The proposed [Olympus dashboard](../../docs/olympus.md) remains a future K3s workload.
