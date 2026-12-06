# Current configuration exports and recovery evidence

The repository does not yet reproduce the live stack. Read-only host output supplied on 2026-12-06 provides current VM allocations and versions, but did not include the authored service/network configuration files needed for reproducibility. An earlier SSH attempt to Apollo and Athena timed out on 2026-10-09; that historical access result is not evidence about current availability.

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
| Apollo guest definitions and host versions | Operator-supplied `qm config 101/102`, `pveversion -v`, and `uname -r` output; resource facts are reflected in [infrastructure](infrastructure.md). | Sanitized source files/command exports, preserving required VM settings while redacting MACs and UUIDs. |
| Apollo storage and backup inventory | `pvesm status`, `pvesm list Storage`, dump listing and backup logs supplied. | Storage definitions and schedule/prune configuration in a sanitized export. |
| Athena monitoring stack | Container list and runtime health supplied; no authored Compose, Prometheus, Loki, Alloy or Grafana provisioning content supplied. | Read-only copies of authored source files and volume/bind-mount mapping; redact credentials. |
| Hermes host services | K3s version, Docker container list, sockets, disk and node metrics supplied. | Netplan, K3s, Alloy and Compose/service definitions, with credential values removed. |
| Active system configuration set | `rg --files` found documentation/placeholders and archived historical examples only for the requested config set. | Capture current sources before constructing any replacements; archived examples must remain labelled historical. |

Apollo output supplied on 2026-12-06 includes `qm config 101/102`, `pveversion -v`, `pvesm status`, backup inventory, and the guest backup logs. VM101 is 4 vCPU/6 GiB/32 GiB; VM102 is 2 vCPU/2 GiB/32 GiB. Post-repair local snapshot jobs completed for both VMs on Dec 6; new archive integrity and restore behavior remain untested. `pvesm list Storage --content backup` inventories local backup entries; it does not establish off-box protection or restore success. Record collection time and redact sensitive fields. The authored Compose/configuration contents and persistent-volume mappings have not yet been supplied; do not infer them from `docker ps` or commit rendered Compose that may expose secrets.

Preserve existing Compose project names, external networks, volume names and host mounts during import. A changed project name can create empty replacement volumes. Do not restart services as part of collecting exports. Record each configuration's original path, destination, validation command and any placeholders requiring local values. Keep real credentials, MAC addresses, and TLS private keys outside Git. Do not fabricate an export from `docker ps`, socket listings, or archived V1 files.

## VM 102 and recovery information still required

- CPU, RAM, disk allocation and guest kernel; do not copy VM 100's resource assumptions.
- Exact current backup identifiers, creation time, scope, retention and local storage location.
- Whether a protected off-box copy exists and who can access recovery credentials.
- Recorded restore test, data/service checks and measured recovery time.

Migration restore verification is historical evidence. Local post-repair VM101/VM102 backups exist, but restore has not been tested and no off-host copy is established. See [recovery](disaster-recovery.md) for the current state. No host backup or restore operation was performed by this repository update.

## First Kubernetes application

[Olympus](olympus.md) is the proposed first workload. No application source, image, service contract or deployable configuration has been supplied in this repository. Add actual application manifests when the application is ready, with a pinned image, resource settings, ingress, secret references, readiness checks and rollback instructions. Do not label empty manifest directories or a throwaway demonstration as a completed deployment.
