# HomeLab lifecycle status and historical project evidence

HomeLab provides permanent learning, experimentation and testing infrastructure. Independent project acceptance is preserved below: the Kubernetes GitOps Platform and DeployLab integration were accepted within scope; AWS platform Floci recovery was accepted with limitations. These are historical project outcomes, not permanent HomeLab services or a new live test. Real AWS runtime acceptance remains separate and incomplete.

## Permanent infrastructure and verified project teardown

HomeLab is permanent infrastructure for learning, experimentation and testing. Apollo/VMs, shared networking, k3s/Docker experimentation capacity, on-demand Floci and central host/Docker observability are infrastructure. The Kubernetes GitOps Platform, DeployLab and AWS Infrastructure Automation Platform are independent temporary validation environments, not permanent HomeLab services.

**GitOps Platform and DeployLab teardown: verified complete on 2026-12-13**, from the operator-supplied verification. All six project pods, five child Applications plus root, three project AppProjects and four NodePorts were removed, along with project RBAC, credentials, renewal timers and Hermes firewall rules. k3s, Argo CD, Traefik, Docker and Tailscale remain operational. Original native Alloy Docker logging was restored; eleven project alerts were removed and remote-write disabled. All eight shared scrape targets are healthy, with the original Prometheus data volume and Athena guarded LAN endpoint retained. Empty project namespaces and the Grafana interview dashboard remain. Floci is installed but stopped; AWS lifecycle is separate. Hermes observed RAM usage decreased from 3154 MiB to 2921 MiB (233 MiB), a point-in-time observation. See [verified results and historical evidence](project-validation.md). No live verification or infrastructure change was performed by this documentation update.

The source review, acceptance results, access failures and documentation validation recorded below belong to the preceding documentation update. This teardown documentation update does not repeat those audits, builds or infrastructure checks. Historical project acceptance is preserved separately from the later verified teardown.

## Evidence classification

| Classification | Meaning / examples |
|---|---|
| Implemented | Source configuration or recorded installation exists: Helm/Argo resources, guards, native Alloy integration |
| Verified at acceptance | Operator/project acceptance records report live checks: six Synced/Healthy Applications, CI/promotion/rollback, endpoints, 14 up targets, 12 healthy/inactive rules, logs, dashboards, NodePorts |
| Independently checked here | Local source and historical snapshots inspected only; exact list below. No independent fresh live host verification |
| Configured but untested | Boot dependencies/persistence, cold-boot readiness/renewal, recovery plans; no conversion to proven behavior |
| Deferred | kube-state-metrics and dependent telemetry, NetworkPolicy enforcement, real AWS runtime gates, off-host copies/restore exercise |
| Proposed | Safer root-owned renewal inputs/token handling, further recovery/hardening improvements; not installed in this task |

## Independently inspected local sources

| Source | Local HEAD observed | Material reviewed |
|---|---|---|
| gitops-platform-config | `5018b5ec174746f40ef381715d75258547047795` | Helm templates/defaults/schema, four environment overrides, all AppProjects/Applications, observer RBAC, Alloy fragment, alert rules, dashboard JSON, base-branch promotion workflow/status code |
| gitops-platform-app | `9a2068e779deb8f02e8acf4695e73e9733647768` | Application endpoints and CI/release documentation |
| gitops-platform-infra | `8488d966a06f39522f92740b82cdb13d35ca3604` | README/playbook/bootstrap scope: Ansible Argo bootstrap only on pre-existing k3s |
| DeployLab | `2bd8bca76f92c465fcba8a9d512fd01b5ca8a1a5` | Flask routes including `/api/runtime`, config/runtime, Dockerfile TMPDIR, CI/release/status documentation |
| aws-iac-platform | `8b5d9e8aba9ff2c4e78c5e195a2c0a276d744769` | Status/operations/backend and compute source context for emulator versus AWS scope |
| HomeLab | Working tree | Existing inventory, host guides, dated incidents, sanitized VM/job/network/Compose/Alloy/Prometheus/Loki exports and existing diagram/validation structure |

These HEADs identify local checkouts; no fetch or GitHub settings API verification was performed. A local source value proves configured desired state, not running state. No application build, scan, Terraform plan, infrastructure test suite or package installation was run.

## Historical acceptance sources

The user's comprehensive acceptance record supplies host-level paths, exact Hermes guard/unit bodies, environment ownership/modes, renewal schedule/results and remaining limitations. Sibling `gitops-deploy-platform/docs/STATUS.md` (December 13) and configuration `observability/README.md` confirm final Kubernetes/production observability acceptance. Sibling `aws-iac-platform/docs/STATUS.md` records functional emulator recovery and residual changes. Existing December 6 HomeLab host exports/incidents remain dated source material. Host output was not recreated from memory.

Acceptance covered GitHub CI/CD; validated immutable image publication/promotion; protected config PRs; Argo reconciliation; dev/prod workloads; GitOps rollback/restoration; DeployLab health/readiness/version; metrics and structured logs; remote-write; confirmed Grafana functionality; healthy rules; four NodePorts and Artemis browser access; enabled/active persistent guard service configuration. Image SHAs, service ClusterIPs, sample performance, target/rule counts and packet counters are acceptance-time observations, not permanent state.

## Inaccessible hosts and missing exact evidence

Read-only SSH attempts to `ops@hermes` and `ops@athena` both failed before connecting: `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`. No SSH configuration was changed. Apollo was not accessed live; existing sanitized records covered its required VM/job inventory. This does not establish that remote hosts themselves are down.

Exact Athena guard rules/unit/Docker-drop-in filename, current Compose mappings/rule mount paths/backup filenames, Hermes Alloy readiness/env drop-in bodies and renewal script content, current Floci Compose and host directory ownership remain unavailable. The guides describe only known behavior and explicitly avoid fabricated unit/rule text. `/etc/alloy` writability, root parsing of observer kubeconfig/exec plugins and token-in-arguments handling could not be determined; renewal remains incompletely hardened.

## Reconciled discrepancies

| Earlier description | Resolution / remaining boundary |
|---|---|
| No k3s workloads, pod logs or Kubernetes metrics; GitOps/CI/Helm future | Superseded by accepted demo/DeployLab deployment, application/Argo metrics and pod logs; historical exercise/incidents retained |
| Infra repository implies full provisioning | Source README says it bootstraps Argo only on existing k3s; it does not provision VMs/k3s |
| December Compose publishes Prometheus everywhere, no receiver/new rules | Snapshot retained as dated export; installed LAN bind/flag/new rules recorded separately; full live export unavailable |
| Old Alloy snapshot only Docker logs/simple ordering | Preserved historical export; active combined collector and later startup/renewal drop-ins documented separately |
| Early `.svc` scrape addresses | Superseded by merged ClusterIP fix; native validation/reload and healthy targets recorded |
| Early Floci :8081 HTTP 503 | Later AWS emulator recovery achieved 200/healthy replacement; does not establish real AWS or AWS DeployLab acceptance |
| Backup ~5.9 GB versus ~6.3 GB / ~5.87 GiB | Units/approximation and archive identity need care; select by QEMU ID/date/log, not size alone |
| Old zstd passes versus later unverified backup integrity | Preserve reported compression checks; no independent integrity/application consistency or full restore guarantee |
| Guest agent enabled | Configuration only; older inactive runtime/skipped freeze remains evidence, later runtime not independently verified |
| Production dashboard source versus import | Sibling Step 10.8 and observability README explicitly record imported/saved; no fresh Grafana UI inspection |
| PR #22/#23 query-fix wording in sibling summary | Source dashboard and milestone record distinguish #22 percentage units from #23 idle error handling; do not infer both were the same fix |
| Argo Synced/Healthy immediately after PR #27, services still ClusterIP | Badge reflected prior observed state; hard refresh yielded actual NodePorts with six apps healthy |
| Athena LAN requests timed out before NodePort deploy | Later sibling acceptance explicitly leaves post-deployment LAN rejection unverified; initial test does not prove final enforcement |
| Source `percentunit` expectation | DeployLab ratio panels use percentunit 0–1; demo 5xx panel source still uses short unit, so do not claim universal percentage formatting |
| KSM planning text in early spec/status | Final acceptance defers KSM and dependent panels/alerts; investigation/scans not reopened |

## Security and operational limitations

Single physical host; single k3s node; no node-level HA or zero-downtime guarantee; NetworkPolicy disabled; no off-host backup, independently verified integrity or full VM restore. Guard and Alloy/renewal cold boot untested. Post-deployment NodePort unauthorized LAN rejection and Athena unauthorized LAN rejection unverified. Alert firing/routing/notifications untested. KSM deferred. Source-to-image provenance incomplete, no evaluated SLSA level for investigated KSM. Log-level classification discrepancies and uninvestigated error-classified records remain. Floci retains four residual proposed updates and readback limitations. Real AWS runtime gates remain open. Guard scope excludes alternate/local access paths; LAN remote-write has no application TLS/auth. Renewal privilege-boundary review incomplete. No production security certification is claimed.

The inherited Apollo power/storage concerns, Proxmox exporter credential issue, Athena disk incident and retired Hestia services remain preserved. See [configuration gaps](configuration-exports.md), [security](security.md), [recovery](disaster-recovery.md), and [roadmap](roadmap.md).

## Previous documentation validation

Local links/code fences across 30 current Markdown files and all six embedded/standalone diagram pairs passed with zero errors; `git diff --check` passed. Mermaid text parity was checked; no rendering check was run. No comprehensive suite, application tests/builds/scans or live recovery procedure was run.

## Previous documentation work boundary

Only Markdown and Mermaid documentation was changed. No infrastructure, application/config manifests, host firewall, VM, service, credential, workload, Docker volume or Terraform state was modified. Recovery and refresh commands are documented only. Existing untracked `docs/history/post-fix-verification.md` and `portfolio-export/` were present at task start and were not modified. Initial authoring made no commit or push; the user subsequently authorized final diff review and a local commit on a separate documentation branch. Pushing remains manual through the protected-main pull-request process. Final review found no exposed credentials or unrelated changes in the intended files; Floci's documented dummy values are the only credential assignments. Validation was not repeated. See [completion report](completion-report.md) for the changed-file inventory and commit message.
