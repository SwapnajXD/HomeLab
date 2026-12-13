# Evidence-supported project claims

Separate permanent HomeLab operations from independent projects temporarily validated with its resources; retain project outcomes as historical evidence. GitOps Platform and DeployLab teardown was operator-verified complete on 2026-12-13; retained shared services and demonstration artifacts are documented separately. See [project lifecycle](project-validation.md). Use dated acceptance evidence and distinguish operator verification from independent checks. See [status](STATUS.md) for the source and limits.

- Operated a Proxmox HomeLab separating virtualization, central observability and shared Kubernetes experimentation responsibilities across Apollo, Athena and Hermes.
- For the independent temporary Kubernetes project, built a CI-to-GitOps delivery path with validated immutable GHCR digests, protected configuration PRs, trusted promotion policy and Argo CD reconciliation into development/production.
- Integrated the stateless DeployLab Flask application with health probes, resource controls and configured pod security restrictions; demonstrated a Git-controlled rollback of the GitOps demo.
- Extended existing Prometheus/Grafana/Loki with native Alloy service/pod discovery, per-pod DeployLab metrics, structured Kubernetes logs, restricted observer RBAC and scheduled short-lived token renewal.
- Configured four direct NodePorts with a dedicated pre-DNAT nftables guard and recorded browser access through Tailscale.
- Developed AWS infrastructure automation against Floci with functional emulator acceptance and documented residual drift; real AWS deployment remains incomplete.
- Recovered Athena's full root filesystem through online LV/filesystem expansion and verified telemetry recovery; investigated Apollo power/storage issues while retaining uncertainty about root cause.

Do not claim production users, node-level HA, zero downtime, penetration-tested security, full source-to-image provenance, fully hardened renewal, complete Kubernetes-state monitoring, tested VM recovery, off-host protection or alert notification delivery. Compression checks reported in old records do not prove restore success or independent integrity verification. Host power/storage reliability remains unresolved. Preserve the existing [incident history](history/) as evidence of operations work.
