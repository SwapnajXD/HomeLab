# Configuration and dependency inventory

This is the central inventory of configuration introduced, modified or relevant to the platform. It is documentation, not an automated installation bundle. `Unknown` means not independently inspected; do not infer standard ownership/mode. Host acceptance facts came from supplied records; local source inspection is listed separately in [status](STATUS.md).

Abbreviations: **A** = recorded host/project acceptance; **S** = local source/sanitized snapshot inspected; **U** = exact live contents unexported/unverified. Root paths and credential locations are operational references, not permission to expose their contents.

## Lifecycle classification

This maintenance inventory preserves recorded configuration paths and project-era dependencies, not a permanent-service inventory. [GitOps Platform and DeployLab teardown was verified complete on 2026-12-13](project-validation.md): project RBAC, credentials, renewal timers, four NodePorts and Hermes project firewall rules removed; original Alloy Docker logging restored; eleven alerts removed and remote-write disabled. Shared k3s/Argo CD/Traefik/Docker/Tailscale, empty project namespaces, Grafana interview dashboard, Athena guarded LAN endpoint and original Prometheus data volume remain. Floci is installed but stopped. File-by-file deletion and remaining unit/drop-in details were not supplied; historical path rows do not assert present installation.

| Lifecycle | Configuration scope |
|---|---|
| Permanent shared infrastructure | Apollo VM/network/backup records; Hermes k3s/SQLite and retained Argo CD, Netplan, Docker/Floci runtime, native Alloy host/Docker collection; Athena Compose services, volumes, existing exporters/Loki/Grafana/InstanceDown |
| Removed project integration / historical source | Project pods, six Applications, three project AppProjects, four NodePorts, RBAC/credentials/renewal timers, Hermes project firewall rules and eleven alerts removed. Source manifests/paths below preserve implementation evidence, not active resources |
| Verified retained host state | Original Alloy Docker logging restored; Athena guarded Prometheus LAN endpoint and original data volume retained, remote-write receiver disabled; interview dashboard retained. Exact surviving unit/drop-in files not supplied |

Ownership, permissions, verification and backup details below remain useful even for temporary resources. The teardown results above supersede the historical project dependency record; do not reinstate removed integration from the old path inventory. AWS emulator project state/stack resources remain independently owned, not permanent HomeLab services.

## Hermes — historical configuration paths unless explicitly retained

| Configuration file / unit | Purpose / manager | Ownership / mode | Backup / recovery source | Reload/restart and dependencies | Evidence |
|---|---|---|---|---|---|
| `/etc/rancher/k3s/config.yaml` | k3s server settings incl. recorded Tailscale TLS SAN; operator/k3s | Unknown | Protected VM/config backup; exact export missing | k3s restart for effective server changes; service requires NodePort guard | A/U |
| `/var/lib/rancher/k3s/server/db/state.db` + WAL/SHM | SQLite cluster datastore; k3s | Unknown; sensitive | Consistent SQLite/VM recovery point, not a live file copy | Isolated restore; see recovery | A/U |
| k3s server token (exact live file path not inspected) | Required cluster credential; k3s | Not inspected; credential | Locate securely and preserve with consistent recovery material | Required to recover server bootstrap state | Required recovery scope; contents never read |
| `/etc/nftables.d/gitops-nodeport-guard.nft` | Four incoming NodePort guard; operator/nftables | Unknown | Exact acceptance text in [security](security.md) | Validate then dedicated-table load; pre-DNAT | A/U |
| `/etc/systemd/system/gitops-nodeport-guard.service` | Persistent oneshot; systemd | Unknown | Exact acceptance text in security | daemon-reload after edit; enabled active (exited) recorded | A/U |
| `/etc/systemd/system/k3s.service.d/20-nodeport-guard.conf` | k3s Requires/After guard | Unknown | Exact acceptance text in security | daemon-reload; effective on next k3s start; k3s was not restarted | A/U |
| `k3s.service` (vendor file location unexported) | Existing cluster service | Unknown | Installed k3s + protected server config | Requires/After NodePort guard; renewal depends on k3s | A/U |
| `/usr/bin/alloy` | Native Alloy 1.19.2 executable | Unknown | Installed package, not config backup | Validate before reload | A/U |
| `alloy.service` (vendor unit location unexported) | Native collector as alloy | Unit ownership unknown | Dec 6 audit unit snapshot (truncated; not installable) | `/etc/default/alloy`, state `/var/lib/alloy/data`, Tailscale and observer token | A/S; later effective unit U |
| `/etc/default/alloy` | Vendor launch settings/listener options | Unknown | Not exported | Service restart if environment/arguments change | Historical A/U |
| `/etc/alloy/config.alloy` | Project-era combined collector; original native Docker logging restored on 2026-12-13 | root:alloy / 0640 | `/root/alloy-gitops-backup/config.alloy`, `config.before-clusterip-fix.alloy`, `config.before-deploylab.alloy` | Native validate then controlled reload; observer + Athena endpoints | A; current fragment S |
| `/etc/alloy/config.deploylab-candidate.alloy` | Temporary candidate; not active | Unknown | Preserve; not a recovery default | Never load without review/validation | A/U |
| `/etc/systemd/system/alloy.service.d/10-tailscale-ready.conf` | Bounded listener-address readiness | Unknown | Exact body unavailable; behavior in [Alloy](services/alloy.md) | daemon-reload/restart; tailscaled/address `100.91.200.31/32` | A/U |
| `/etc/alloy/gitops.env` | Remote-write URL environment | root:alloy / 0640 | Backup location unrecorded; nonsecret URL documented | Restart to reread service environment | A/U |
| `/etc/systemd/system/alloy.service.d/20-gitops.conf` | Load gitops.env | Unknown | Exact body unexported | daemon-reload/restart | A/U |
| `/etc/alloy/hermes-observer.kubeconfig` | Dedicated observer TokenRequest auth | alloy:alloy / 0600 | Regenerate securely via reviewed renewal; no tokens in Git | Atomic replacement then Alloy restart via renewal | A/U |
| `/usr/local/sbin/renew-alloy-observer-token` | Root renewal workflow | 0700; owner unverified | Exact script backup unrecorded | Root oneshot; requires k3s; hardening review open | A/U |
| `/etc/systemd/system/alloy-observer-renew.service` | Root oneshot renewal | Unknown | Exact body unexported | Requires/After k3s; post-success Alloy try-restart | A/U |
| `/etc/systemd/system/alloy-observer-renew.timer` | Six-hour renewal, persistent | Unknown | Calendar text in Alloy guide | daemon-reload/timer restart for schedule changes | A/U |
| `/etc/systemd/system/alloy-observer-renew.service.d/10-restart-alloy.conf` | Post-renewal try-restart Alloy | Unknown | Exact recorded body in Alloy guide | daemon-reload; restart runs after successful renewal | A/U |
| `/home/ops/apps/floci/compose.yml` | Docker AWS emulator | Unknown | Pre-port-change copy exists; basename unrecorded | Compose recreation for port mapping; Docker/socket dependency | A/U |
| `/home/ops/apps/floci/data` | Emulator persistence bind to `/app/data` | Unknown | Backup policy unverified | Preserve with state/backend identity | A/U |
| `01-hermes.yaml` snapshot (live directory not independently checked) | Netplan bridge/IP configuration | Unknown | `infrastructure/hermes/01-hermes.yaml` | Changes require planned networking operation | S |

## Athena — historical configuration paths with retained shared services

| Configuration file / unit | Purpose / manager | Ownership / mode | Backup / recovery source | Reload/restart and dependencies | Evidence |
|---|---|---|---|---|---|
| `/home/ops/homelab/docker-compose/telemetry/docker-compose.yml` | Existing telemetry project, remote-write receiver/publish change | Unknown | `/home/ops/gitops-observability-backup` (0700), exact Compose copy filename unknown | Reviewed compose recreation of prometheus only; preserve image/volumes | Dec 6 snapshot S; later changes A |
| `.../telemetry/prometheus/prometheus.yml` | Existing scrape/rule config; path prefix above | Unknown | Same restricted backup directory; exact name unknown | Native promtool then SIGHUP to prometheus | S/A; current rule_files U |
| `.../telemetry/prometheus/alert.rules.yml` | Existing infrastructure InstanceDown | Unknown | Same backup directory | Preserve inode if bind-mounted; promtool, SIGHUP | S/A |
| GitOps live alert bind source/destination **unexported** | Source `observability/prometheus/gitops-alerts.yml` in config repo | Unknown | `/home/ops/gitops-observability-backup/gitops-alerts.before-prod.yml` | Discover mount; write in place, promtool, SIGHUP | Source S; installed/load A; exact live path U |
| `.../telemetry/prometheus/pve.yml` | Proxmox exporter credential config | Unknown; secret | Private recovery store; no value exported | Follow exporter service config handling after separately authorized rotation | Sanitized placeholder S; credential issue historical |
| `.../telemetry/loki/loki-config.yaml` | Existing Loki storage/retention | Unknown | Repo sanitized snapshot, live backup unrecorded | Loki config changes require controlled service handling | S; no integration retention change |
| `.../telemetry/alloy/config.alloy` | Existing Athena Docker log collector | Unknown | Repo snapshot | Validate then controlled reload/restart | S |
| `/etc/nftables.d/prometheus-guard.nft` | Forwarded Prometheus ingress restriction | Unknown | Live copy needed; exact file not exported | Dedicated table validation/load; bridge ID dependency | Behavior A; exact U |
| `/etc/systemd/system/prometheus-guard.service` | Enabled guard oneshot before Docker/tailscaled | Unknown | Exact file not exported | ExecStart loads file; ExecStop deletes table | A/U |
| Docker service drop-in, **filename unexported** | Requires/After Prometheus guard | Unknown | Exact file not exported | daemon-reload; effective Docker startup dependency | A/U |
| `docker.service` / `tailscaled.service` | Existing runtime/network services | Unknown | Vendor installation/host configuration | Docker requires guard; guard ordered before both | A/U |
| `nftables.service` | Default global ruleset manager, disabled | Unknown | Existing host state | Do not enable blindly; can disrupt Docker/Tailscale | A/U |
| `/home/ops/gitops-observability-backup` | Historical Compose, iptables, ip6tables and alert copies | Directory 0700; owner unknown | Preserve existing historical files | No reload; filenames except alert copy unavailable | A/U |
| `telemetry_prometheus_data`, `telemetry_grafana_data`, `telemetry_loki_data` | Persistent Docker volumes | Docker-managed; permissions uninspected | Existing VM backups; no independent volume-backup proof | Do not replace/delete during config recovery | S/A |

## Apollo and source-controlled integration

| Configuration | Purpose / manager | Ownership / permissions | Backup/reload/dependencies | Evidence |
|---|---|---|---|---|
| `/etc/pve/qemu-server/101.conf`, `102.conf` | Hermes/Athena VM configuration, Proxmox | Not inspected | Sanitized examples in infrastructure/apollo; apply only via planned VM administration | S |
| `/etc/pve/jobs.cfg` | Monthly all-guest snapshot zstd backup to Storage | Not inspected | Sanitized `vzdump-job.example.cfg`; no schedule edit here | S/A |
| `/etc/network/interfaces` | Apollo private bridge | Not inspected | Sanitized interfaces snapshot; console/planned network change required | S |
| `apollo-firewall.service` + `override.conf` + firewall source | Existing Apollo NAT/firewall | Not inspected; exact live script path see snapshot | Retained under infrastructure/apollo/firewall; not executable recovery material | S |
| `argocd/root.yaml`, `argocd/apps/`, `argocd/projects/` | Config repo GitOps authority | Git permissions/protected PRs | Git history; Argo automated prune/selfHeal; root discovers direct children | S/A |
| `charts/gitops-platform-app/`, `envs/` | Helm deployment, quota, LimitRange, ports/probes | Git permissions | Git history; merge then Argo reconciliation | S/A |
| `observability/kubernetes/alloy-observer/alloy-observer-rbac.yaml` | Three namespace Roles/Bindings + SA | Git permissions | Git history; Argo observability Application | S/A |
| `observability/alloy/hermes-workloads.alloy` | Host Alloy Kubernetes fragment | Git permissions | Git history; merge into full host config, native validation/reload | S/A |
| `observability/prometheus/gitops-alerts.yml` | 11 platform rules plus retained InstanceDown elsewhere | Git permissions | Git history; manual host transfer/validation/reload | S/A |
| `observability/grafana/gitops-platform.json` | One combined dashboard with dev/prod sections | Git permissions | Git history; manual import/save, no automatic provisioning claim | S/A |

## Historical project-era dependency relationships

The following describes dependencies at project acceptance, not a post-teardown unit inventory. Shared services remain operational, but project renewal/credentials/Hermes rules were removed. Apollo supplies Hermes/Athena VM compute, disk and local backups. Hermes k3s Requires/After the NodePort guard. Alloy waits for Tailscale address readiness. Observer renewal requires k3s; successful renewal runs Alloy try-restart. Athena Docker requires its Prometheus guard. Hermes Alloy sends metrics to Athena Prometheus and logs to Athena Loki. Grafana reads both. Argo CD reconciles GitHub with read-only repository credentials; CI writes promotion branches/PRs with a separate identity. These dependencies must be checked during recovery, not inferred from process status alone.

## Export gaps and snapshot preservation

Existing checked-in Compose, Prometheus and Hermes Alloy files remain December 6 snapshots. They are intentionally preserved and were not silently rewritten as supposedly live exports. Later project integration and the verified teardown are documented here; the current native Alloy Docker logging was restored and Prometheus remote-write disabled. Missing exact exports include Athena guard/unit/Docker drop-in, current Compose/rule mount map, Hermes renewal script and most drop-ins, Floci mappings, k3s config, Apollo storage definitions and current Grafana datasource/DB state. GitOps dashboard source exists in the config repo; it is distinct from an export of current Grafana state.

No credentials, private keys, state/database content, observer token or secret environment values were copied. Older reports of zstd compression checks are historical and do not establish independently verified backup integrity or restore. See [status](STATUS.md) for discrepancies and [recovery](disaster-recovery.md) for planned actions.
