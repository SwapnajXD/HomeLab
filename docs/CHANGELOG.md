# Documentation changelog

## 2026-12-13 — Separate permanent infrastructure from temporary projects

- Corrected HomeLab's purpose to permanent infrastructure for learning, experimentation and testing; classified Kubernetes GitOps, DeployLab and AWS automation as independent temporary validation projects.
- Removed project workloads/endpoints from permanent architecture and service inventories; preserved the project-era diagram, access inventory and acceptance/operational evidence separately.
- Marked Kubernetes project teardown pending, with a documentation-only ownership/dependency checklist; no cleanup is claimed.
- Synchronized affected permanent Mermaid diagrams and the separate project validation diagram; scoped configuration/runbook/host references to shared infrastructure or installed project attachments.
- Preserved unrelated history/configuration and existing untracked files. No infrastructure changes, comprehensive audits or builds; only focused documentation review/checks and a local commit, with no push.

## 2026-12-13 — GitOps, DeployLab and AWS emulation integration

- Updated existing overview, inventory, architecture/network, Kubernetes, observability, operations and recovery guides to reflect accepted platform work.
- Documented Apollo VM101/102/local backup topology and untested isolated SQLite/VM recovery.
- Documented Hermes Argo/GitHub delivery governance, workloads/resources, guarded NodePorts, native Alloy/observer renewal and Floci port/emulator recovery.
- Documented Athena remote-write, forwarded-traffic firewall, existing telemetry volumes, alerts and confirmed dashboard imports.
- Added security, native-Alloy, Floci, observability/firewall runbooks, configuration dependency inventory and evidence/status register.
- Synchronized six standalone Mermaid diagrams with current guides; preserved Hestia, unrelated services, archives and incident records.
- Distinguished source inspection, historical acceptance, configured-but-untested, deferred and proposed work. No infrastructure change, credential renewal, build, vulnerability scan or comprehensive test suite.
- Final diff review found no exposed credentials or unrelated changes in the intended 32 files; the only credential assignments are emulator dummy values. A separate documentation branch/local commit was authorized after authoring; pushing and protected-main PR review remain manual. Validation was not repeated during final review.

Older chronology remains in [project timeline](history/project-timeline.md), [incident records](history/) and [archived legacy changelog](../archive/documentation/changelog-legacy.md).
