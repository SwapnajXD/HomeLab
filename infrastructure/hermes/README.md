# Hermes infrastructure

The operator supplied sanitized [Netplan](01-hermes.yaml) and partial Alloy systemd unit output on 2026-12-06. The unit output confirms `Restart=always`, storage at `/var/lib/alloy/data`, and `$CONFIG_FILE` as the config path; `/etc/default/alloy` and the Alloy config contents were not supplied. Netplan is a source snapshot and has not been applied or validated here. Hermes is VM 101, Ubuntu 24.04.5, 4 vCPU, 6 GiB RAM, 32 GiB disk, LAN `10.10.10.11`, running single-node K3s `v1.36.4+k3s1`. Floci runs via Docker Compose on-demand, according to the operator.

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

Hermes cAdvisor is `0.60.5`. Host systemd Alloy reads Docker logs, labels them `host="hermes"`, and pushes to `http://100.93.224.83:3100/loki/api/v1/push`. Its HTTP interface is `100.91.200.31:12345`. The operator reports fresh logs queried after migration. The proposed [Olympus dashboard](../../docs/olympus.md) remains a future K3s workload.
