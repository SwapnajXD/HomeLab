# Configuration, dependency and export inventory

This inventory separates retained shared infrastructure, persistent project attachments and retired integration. Latest evidence is December 20, 2026; installed source and historical acceptance do not prove current contents, permissions or service health. See [canonical status](STATUS.md).

Generic implementation paths below are references, not copies of private operational profiles. Exact runtime anchors, identities, bind addresses, rendered rules, state metadata, recovery archives and secrets remain private. Source examples are not live exports.

## Retained shared infrastructure

| Scope / reference | Ownership and dependency | Evidence / export boundary |
|---|---|---|
| Apollo Proxmox guest/network/backup definitions | HomeLab; VM lifecycle, routing and local backups | December 6 sanitized examples retained unchanged; full storage/current configuration incomplete |
| Hermes `k3s.service`, `/etc/rancher/k3s/` | Shared cluster; observed SQLite, not etcd | Current server config and effective drop-ins unexported; retired NodePort guard must not be assumed required |
| k3s SQLite datastore and server token | Sensitive recovery set, including consistent WAL-aware DB/config/token | Exact protected recovery inventory required; never publish token, certificates/private keys or DB |
| Shared Argo CD/Traefik and cluster components | Shared platform; project Applications removed | Installation retained; fresh version/readiness and other owners unverified |
| Native `alloy.service`, `/etc/alloy/config.alloy`, `/etc/default/alloy`, `/var/lib/alloy/data` | Existing Hermes collection; accepted Floci file components additive | December snapshot predates additions; effective listener/readiness drop-ins and permissions need current private inventory |
| Athena telemetry Compose, Prometheus/Loki/Alloy config | Shared project/services/volumes; preserve current jobs and internal datasources | December 6 snapshots are incomplete historical exports; full live Compose/mount/argument map missing |
| Prometheus/Grafana/Loki/Alloy persistent state | Shared storage/retention; preserve volume identities and Alloy positions | Current DB/datasource/routing exports and per-volume capacity not independently inspected |
| Athena Prometheus guard and Docker dependency | Existing dedicated host access control | Exact current rule/service/drop-in exports incomplete; receiver remains disabled |

## Persistent AWS project integrations

| Reference / component | Accepted responsibility and dependencies | Preservation / recovery |
|---|---|---|
| `floci-persistent.service` | Sole Floci lifecycle owner; Docker restart `no`; Requires/After Docker, Tailscale and Floci observability firewall; network-online ordering | Existing container adopted, no recreation; configured enabled at acceptance, cold boot unverified |
| `/usr/local/libexec/floci-persistent.py` | Accepted guarded lifecycle helper | Root-owned implementation/private inputs; use canonical supervisor source, not copied historical kits |
| `/etc/floci-persistent/profile.json` | Private container/image/mount/catalog/network/guard identity checks | Root-owned/private; never commit or replace with synthetic example; exact active profile uninspected here |
| Persistent Floci data and read-only combined image catalog | Preserve emulator/backend/history and qualified release mappings | Exact sources/ownership private; cold backup includes data/catalog/profile, not a running-file copy |
| Supervisor state/maintenance controls | Bounded retry state, durable maintenance latch and invocation-bound detach | Preserve evidence and diagnose latch; do not clear state or bypass ownership using Compose |
| `floci-observability.service` and private collector configuration | Native observer using existing trusted Alloy identity; actual private endpoint/source guard | Public source unit/config example is not an exact host export; protect code/config and retain private installation receipt |
| Collector state/spool and event inbox/outbox | Sanitized persistent batches/cursors, bounded storage, independent event transport | Preserve cursors, batches and Alloy positions; exact paths/ACLs and installed code prefix stay in private inventory |
| Additive Hermes Alloy file components | Existing service forwards sanitized batches to existing Loki | Validate full merged config; do not replace shared pipelines with the project fragment |
| Athena Floci Prometheus scrape job | Pull from restricted Hermes native observer | Preserve shared jobs; remote-write disabled; discover actual mounted config before future reload |
| Dedicated Grafana dashboard and eleven Grafana rules | AWS project-owned monitoring using existing datasources/contact point | Canonical source in AWS project; exact UIDs/routing/receipts private; do not confuse with retired Prometheus rules |
| `floci-observability-firewall.service` and dedicated host guards | Persistent source restrictions, observer startup dependency and supervisor prerequisite | Installed private render, not public templates, is recovery authority; preserve unrelated tables |
| Athena persistent monitoring guard | Accepted loader and narrow Android IPv4 Grafana exception | Final acceptance supersedes earlier guard fingerprints; exact exception/allowlists remain private; no full-table replay |
| Tailscale policy | Approved exact policy activation and retained access scope | Private candidate/applied-export comparison accepted; no policy contents or device identities exported |

## Retired GitOps project integration

Project Applications/AppProjects, workload access, four application NodePorts, observer RBAC/credentials/renewal and eleven GitOps Prometheus rules were removed December 13. Original native Docker logging was restored then; later Floci additions are a separate accepted integration. Historical project environment files, renewal scripts/timers and NodePort-guard drop-ins are not active recovery requirements. File-by-file surviving residue and effective dependencies still require verification.

Empty project namespaces and historical Grafana dashboard were retained. Do not re-enable remote-write or resurrect retired access merely to make an old checklist pass. Future redeployment belongs to the [project runbook](project-validation.md#maintainer-source-index).

## Export gaps and safe use

Checked-in VM, network, telemetry and native Alloy snapshots remain dated and unchanged. Missing current exports include effective service/drop-ins, host guard renders, Compose bind/mount/argument map, Floci private profile inventory, collector permissions/state layout and Grafana datasource/dashboard/rule/routing state. Private mobile/policy acceptance was located, but detailed remote root backups were not fetched again.

For future authorized export, record source host, date, owner, permissions, dependency, backup and evidence scope; redact identities/addresses/credentials/state before publication. Keep the exact recovery copy restricted. Do not overwrite historical snapshots to imply a live export or use source templates as accepted installed text. See [Floci](services/floci.md), [security](security.md), [operations](operations.md) and [recovery](disaster-recovery.md).
