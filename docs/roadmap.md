# Roadmap

Prioritize a dependable, explainable platform over adding tools. Completed items below have dated evidence in the repository or operator-supplied host output; they are not claims of production readiness.

## Current baseline

- Apollo runs Proxmox VE and hosts Athena and Hermes on a private bridge.
- Athena provides Prometheus, Grafana and Loki; its disk exhaustion incident was repaired by extending the guest root LV to 30 GiB.
- Hermes runs a single-node K3s lab and on-demand Floci. Hermes host/Docker metrics and Docker logs have reached Athena.
- Sanitized host and service configuration snapshots exist, but the repository is not a full automated rebuild system.
- Local post-repair VM backups exist and passed compressed-stream integrity checks. No off-host copy or restore test is established.

## Priority 1 — Protect and operate the platform

- [ ] Establish an independent off-host backup copy and verify checksums.
- [ ] Resolve or mitigate Apollo's repeated unclean shutdowns; avoid relying on the SATA backup disk as the only copy.
- [ ] Decide and document backup schedule, retention and guest-agent operation.
- [ ] Add an external heartbeat and disk-space alert; test delivery and recovery.
- [ ] Export Grafana dashboards/data sources and the remaining sanitized host configuration.

## Priority 2 — Make the Kubernetes lab demonstrable

- [ ] Document K3s namespaces, RBAC, secrets handling and resource policy.
- [ ] Add Kubernetes/containerd metrics and workload log collection if in scope.
- [ ] Deploy a real application (Olympus is a candidate), with ingress, probes, resource requests/limits and a measured rollback.
- [ ] Validate persistent storage only for a workload that needs it.

## Priority 3 — Reproducibility and delivery

- [ ] Pin container image versions and test the sanitized telemetry stack in an isolated environment.
- [ ] Add Ansible or another configuration-management tool for a clearly scoped repeatable host baseline.
- [ ] Add CI/CD, Helm and GitOps incrementally, each with a tested failure/recovery path.
- [ ] Consider real cloud only with cost limits, cleanup automation and a concrete learning objective.

## Deliberate non-goals for now

Multi-node Kubernetes, high availability and production traffic are not current claims. Terraform/Floci history demonstrates local AWS-compatible experimentation, not provisioning of this homelab or real AWS infrastructure. See [resume-safe claims](resume-claims.md) and [retired services](history/retired-services.md).
