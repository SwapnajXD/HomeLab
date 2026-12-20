# HomeLab lifecycle and evidence status

Documentation reconciled on **2026-12-20** against completed project records and retained private access acceptance. This is the canonical HomeLab lifecycle summary. No live health check, acceptance rerun or infrastructure operation was performed for this reconciliation. “Last recorded operational” describes dated evidence, not present availability.

## Lifecycle and evidence table

| Classification | Scope | Last recorded state / evidence | Boundary |
|---|---|---|---|
| Permanent shared HomeLab infrastructure | Apollo Proxmox, storage, routing/networking and local VM backups; Hermes k3s, Argo CD, Traefik, Docker, Tailscale and native Alloy; Athena centralized Prometheus, Grafana, Loki, Alloy and supporting exporters/services | December 6 host snapshots and December 13 GitOps retirement record; later AWS acceptance through December 20 preserves shared infrastructure | No new hosts, hardware or allocations inferred; current health unverified |
| Persistent project-specific integrations | Floci runtime/data/read-only image catalog, systemd supervisor, native observer, additive Alloy/spool and Prometheus scrape, Grafana dashboard/rules, persistent access guards | AWS closeout December 20 records these retained; observability activation accepted December 17 | Installed persistence is distinct from a permanent HomeLab application; ownership remains with the AWS project |
| Last recorded operational state | Shared cluster/monitoring retained after GitOps retirement; Floci supervised and its dev application accepted at AWS closure | December 13 for GitOps retirement; December 20 latest AWS closeout evidence | Neither date is a fresh service-health observation by this documentation task |
| Retired project workloads | Kubernetes GitOps demo and DeployLab dev/prod, root/five child Applications, three AppProjects, four application NodePorts, dedicated observer credentials/renewal and project monitoring additions | Retirement verified December 13 | Shared k3s/Argo CD/Traefik and monitoring retained; empty project namespaces and historical dashboard retained |
| Retained project workloads | Floci dev DeployLab ASG/application restored to immutable Release A | Final scoped cleanup/redeployment accepted by December 20; only the application ASG was deleted/recreated | AWS project was not fully torn down; this is not a permanent HomeLab application |
| Optional future deployments | GitOps interview redeployment, Olympus, D2Bus, kube-state-metrics, real AWS deployment | No subsequent end-to-end GitOps redeployment accepted; real AWS deferred | Source/configuration or a plan does not establish deployment |
| Historical acceptance results | GitOps implementation/promotion/rollback/retirement; AWS transitions/rollback, strict zero-change convergence, guarded recovery, controlled restart and scoped cleanup/redeployment | Completed within their recorded scopes; latest project closeout December 20 | Measurements and accepted results remain historical |
| Historical access acceptance | Approved Tailscale policy activation and narrow persistent Android Grafana exception on Athena | Final private acceptance closed December 20; operator confirmed Android access, counter increase, persistence and prior restrictions | IPv4 Grafana exception only; not broad mobile monitoring access or reboot acceptance |
| Unverified current health and disaster recovery | Present processes/endpoints/targets/rules, current credentials/guards, cold boot/shutdown, dependency recovery, full VM/host restore, off-host protection and sustained capacity | Not checked here | No current availability, full disaster recovery, RPO/RTO or HA guarantee |

## Project closeout

The **Kubernetes GitOps Deployment Platform** implementation and acceptance are complete. Temporary workloads were retired on December 13; shared services and the historical dashboard remain. Public showcase finalized at `79a10f8`, confirmed in the local checkout. Subsequent end-to-end redeployment and clean-room installation remain unverified. See [project lifecycle](project-validation.md) and the [public showcase](https://github.com/SwapnajXD/gitops-deploy-platform).

The **AWS Infrastructure & CI/CD Platform** Floci scope is complete, repository finalized at `27387d6`, confirmed in the local checkout. Release A was restored at final lifecycle acceptance; persistent runtime, data/catalog, monitoring and other retained project infrastructure were preserved. Real AWS deployment remains deferred. The [AWS platform repository](https://github.com/SwapnajXD/aws-iac-platform) is public; private operational evidence remains excluded.

## Accepted results and remaining limits

- Floci's existing container was adopted without interruption/recreation. `floci-persistent.service` is the lifecycle owner; Docker restart policy is `no`.
- One controlled restart recovered the application in **39.729 seconds against a 300-second budget**. This is not zero downtime, a host reboot, an outage-duration measurement or full disaster recovery.
- Final AWS acceptance records strict zero-change convergence and preserved backend/history/locking. Earlier four-change drift and Nginx recovery are superseded stages, not current blockers or the final application architecture.
- Eleven Floci **Grafana** rules were enabled with healthy/normal evaluation at acceptance. Telegram firing and resolved delivery were operator-confirmed December 17. This does not establish delivery for retired GitOps Prometheus rules or every shared infrastructure alert.
- Earlier catalog maintenance exceeded the recovery budget: 457.1 seconds of application outage. Later controlled recovery does not erase that limitation.
- Genuine controller-event delivery acceptance, complete startup/terminal logs, guest-file rotation, sustained resource/spool/retention soak and host boot/shutdown remain deferred or unverified.
- One physical host and one Kubernetes node provide no node-level HA. GitOps NetworkPolicy was disabled; kube-state-metrics remained deferred. Full VM restoration, independent VM-backup integrity and off-host protection remain unverified.

## Evidence sources and precedence

| Source reviewed locally | Use |
|---|---|
| GitOps project `docs/STATUS.md`, configuration `docs/acceptance.md` and `docs/teardown-redeployment.md` | Completed scope, December 13 retirement, retained infrastructure and future redeployment limits |
| AWS project `docs/STATUS.md`, `docs/floci-acceptance.md`, `docs/portfolio-completion.md` | Final December 20 lifecycle, Release A retention and measured recovery |
| AWS project `supervision/floci/README.md`, accepted helper/unit and `docs/runbook.md` | Sole lifecycle ownership, dependencies, bounded behavior and future maintenance procedures |
| AWS project `docs/floci-observability.md` and source assets | Observer, metrics/log pipeline, dashboard, Grafana rules and dated notification evidence |
| Private Tailscale approval/activation records, final acceptance JSON and Android correction execution receipt | Exact policy comparison and accepted persistent Grafana exception; no private identities or rendered rules copied |
| HomeLab dated snapshots and incident records | Existing topology, allocations, backup history and prior reliability incidents |
| User closeout direction | December 20 reconciliation date and finalized repository identities; local Git metadata confirms both revisions |

Private access evidence was located in the AWS maintainer checkout. Final acceptance supersedes its earlier prepared-only and Android NO-GO reports. The access transaction preserved a stopped Floci container at that stage; later AWS recovery/supervision acceptance supersedes that stopped-state observation. Private receipts remain unchanged. Remote root backup details were not fetched again, and no access tests were repeated.

The [source index](project-validation.md#maintainer-source-index) links canonical public project documentation. Private operational inventory, profiles, device identities, policy exports, receipts, state metadata and recovery material remain outside public documentation.

## Current verification gaps

Confirm actual service and dependency inventory, Floci container/data/catalog/binds, observer freshness, Grafana configuration/routing, effective IPv4/IPv6 restrictions and backup recency in a separately authorized operational review. Exact current exports and permissions remain incomplete. Enabled units and accepted persistent files do not prove a successful cold boot. Historical counts, packet counters and source configuration do not establish current health.

The [original completion report](completion-report.md), [dated incidents](history/) and archives retain their original scope and wording. Their source revisions and failed SSH attempts belong to those earlier tasks; they were not repeated here. This reconciliation changes documentation only. The approved final review prepares a documentation commit; publication remains manual.

## Documentation validation for this reconciliation

Local validation passed for 34 Markdown files, 210 local links, 11 heading fragments and all six embedded/standalone diagram pairs. All six current diagrams passed Mermaid syntax parsing; the final review records visual rendering separately below. The changed-file candidate passed Gitleaks and focused private-identifier review, and `git diff --check` passed. The final review confirmed public repository identities and converted project references to canonical public URLs. GitHub protection/settings were not reviewed.

Diff scope is Markdown/Mermaid only. Executables, configuration snapshots, dated incident reports, historical project diagram, original completion report and pre-existing untracked portfolio/evidence files were preserved. Local validation used temporary tooling outside the repository; no infrastructure or application/acceptance test ran. The final review stages only the approved documentation for a local commit; no push or publication is performed.

## Focused final pre-commit review

The approved scope remains 37 Markdown/Mermaid files. Existing Chromium/Playwright and temporary Mermaid tooling rendered all six current diagrams; visual review found readable labels and no clipping or overlapping text. No dependencies were installed for this final review. Public GitHub metadata confirms the GitOps showcase, configuration repository and AWS platform repository; project links now use canonical public URLs rather than sibling-checkout paths. Private operational evidence remains excluded.

Completed link/anchor, syntax/parity, lifecycle and secret-scan results were reused. The focused final diff review found no introduced private addresses, credentials, device identifiers, allowlists or profile contents. Dated historical records, snapshots, executables and untracked portfolio/evidence files remain unchanged; the retirement index is the approved living inventory update. Temporary Mermaid tooling is removed after review. The local documentation commit is authorized; push and PR creation remain manual.
