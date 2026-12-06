# Current configuration exports and recovery evidence

The repository does not yet reproduce the live stack. Read-only host output supplied on 2026-12-06 now includes sanitized Apollo/Hermes snapshots and Athena's authored Compose/monitoring configs, but important exports and validation remain outstanding. An earlier SSH attempt to Apollo and Athena timed out on 2026-10-09; that historical access result is not evidence about current availability.

## Required imports

| Source | Required material | Repository destination |
|---|---|---|
| Athena VM 102 | Authored telemetry Compose file, sanitized environment example, image versions, bind mounts and persistent-volume identities | `docker/telemetry/` |
| Athena | Current Prometheus scrape config and alert rules; validate using its deployed Prometheus version | `infrastructure/athena/prometheus/` |
| Athena | Loki config, Alloy config, exporter settings without credentials | `infrastructure/athena/` |
| Hermes | Host Alloy service/config, cAdvisor and Floci authored Compose definitions, sanitized examples | `infrastructure/hermes/` (organize actual imports by service) |
| Apollo | VM 101/102 definitions, version inventory, host network/storage/firewall definitions | `infrastructure/apollo/` |

## Collection status (2026-12-06)

| Export | Evidence available | Still needed for a reproducible export |
|---|---|---|
| Apollo guest definitions and host versions | Sanitized [VM101](../infrastructure/apollo/vm-101.example.conf) and [VM102](../infrastructure/apollo/vm-102.example.conf) snapshots plus version output. | Recheck before reuse; examples omit generated identifiers and are not drop-in restore configs. |
| Apollo networking/firewall | [interfaces](../infrastructure/apollo/interfaces), [firewall source](../infrastructure/apollo/firewall/apollo-firewall.sh.source), [unit](../infrastructure/apollo/firewall/apollo-firewall.service), and [override](../infrastructure/apollo/firewall/override.conf) snapshots. | Storage definition and interfaces.d files remain unavailable. Firewall source is non-executable audit text. |
| Apollo backup schedule | [Vzdump job excerpt](../infrastructure/apollo/vzdump-job.example.cfg); monthly schedule and `repeat-missed 0`. | Prune/retention policy was not supplied. |
| Athena monitoring stack | Sanitized Compose, Prometheus, alert, Loki and Alloy configs are under [`docker/telemetry`](../docker/telemetry/); Compose/Loki/Prometheus/Alloy checks pass locally. Runtime inspection measured Prometheus data at 3.72 GB and root free space at 14 GB. | Local Compose draft sets 15d/7GB Prometheus retention and adds Alloy persistence/log rotation; not applied to host. Proxmox exporter credential intentionally absent. Grafana provisioning/dashboards/data sources not exported. |
| Hermes host services | [Netplan](../infrastructure/hermes/01-hermes.yaml), [Alloy config](../infrastructure/hermes/alloy/config.alloy), [unit snapshot](../infrastructure/hermes/alloy/alloy.service.snapshot), and [ordering drop-in](../infrastructure/hermes/alloy/override.conf.example). `systemctl show` confirms `Restart=always`, 100 ms delay, active/running; state path is `/var/lib/alloy/data`. Hermes reports bridge readiness HTTP 200 and the endpoint switch/restart completed. | Confirm the drop-in's effective `After=tailscaled.service` with `systemctl show`; confirm fresh log delivery after restart. An old replay entry was rejected by Loki's age limit. `/etc/default/alloy`, K3s config, and Floci/node-exporter/cAdvisor compose or run definitions remain outstanding. |
| Docker daemon logging | Athena Compose draft defines bounded per-service json-file logs; daemon configuration was not supplied. | Check whether `/etc/docker/daemon.json` exists and capture safely if readable. |
| Active system configuration set | Sanitized Apollo/Hermes snapshots and Athena service config snapshots now exist; archived examples remain separately marked historical. | Review and validate source snapshots; export remaining Apollo storage/interfaces.d and Hermes Alloy/K3s/Floci files before building deployable replacements. |

Apollo output supplied on 2026-12-06 includes `qm config 101/102`, `pveversion -v`, `pvesm status`, backup inventory, and guest backup logs. VM101 is 4 vCPU/6 GiB/32 GiB; VM102 is 2 vCPU/2 GiB/32 GiB. Post-repair local snapshot jobs completed for both VMs on Dec 6; new archive integrity and restore behavior remain untested. `pvesm list Storage --content backup` inventories local backup entries; it does not establish off-box protection or restore success. Athena's live Compose declares three data volumes identified at runtime as `telemetry_prometheus_data`, `telemetry_loki_data`, and `telemetry_grafana_data`; the local draft adds `alloy_data` and log rotation. The supplied Proxmox exporter password was excluded from the repository and should be rotated.

Preserve existing Compose project names, external networks, volume names and host mounts during import. A changed project name can create empty replacement volumes. Do not restart services as part of collecting exports. Record each configuration's original path, destination, validation command and any placeholders requiring local values. Keep real credentials, MAC addresses, and TLS private keys outside Git. Do not fabricate an export from `docker ps`, socket listings, or archived V1 files.

## VM 102 and recovery information still required

- CPU, RAM, disk allocation and guest kernel; do not copy VM 100's resource assumptions.
- Exact current backup identifiers, creation time, scope, retention and local storage location.
- Whether a protected off-box copy exists and who can access recovery credentials.
- Recorded restore test, data/service checks and measured recovery time.

Migration restore verification is historical evidence. Local post-repair VM101/VM102 backups exist, but restore has not been tested and no off-host copy is established. See [recovery](disaster-recovery.md) for the current state. No host backup or restore operation was performed by this repository update.

## First Kubernetes application

[Olympus](olympus.md) is the proposed first workload. No application source, image, service contract or deployable configuration has been supplied in this repository. Add actual application manifests when the application is ready, with a pinned image, resource settings, ingress, secret references, readiness checks and rollback instructions. Do not label empty manifest directories or a throwaway demonstration as a completed deployment.
