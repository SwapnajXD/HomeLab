# Resume claims

These claims describe evidence in this repository. Host state and operator-reported results are not independently verified by this file.

## Safe to claim now

- Built and documented a single-host Proxmox homelab architecture separating virtualization/networking (Apollo), observability (Athena) and Kubernetes experiments (Hermes), based on the recorded project history.
- Maintained operational shell scripts for bounded local health checks and a guarded Docker Compose telemetry restart; the current V2 Compose export is not present.
- Documented an Athena observability stack using Prometheus, Grafana, Loki and Grafana Alloy, while recording that current deployment exports are missing from the repository.
- Added a Prometheus `InstanceDown` alert rule as reference code; current deployment and notification delivery are unverified.
- Documented Hermes as a single-node K3s lab and recorded a temporary Kubernetes Deployment/Service/Ingress exercise that was cleaned up; no application manifests or lasting K3s workload are present here.
- Preserved historical Terraform examples for AWS-compatible S3 and DynamoDB resources. They are archived and do not establish current provisioning.
- Documented an Athena migration with reported telemetry/data restore checks. Local post-repair backups for VMs 101 and 102 exist on Apollo Storage (2026-12-06); restore not yet tested, and off-host copies are not established.

## Needs work first

- **Reproducible Terraform provisioning:** add and validate current modules for intended infrastructure; the active `terraform/` directory has no provider, resource or variable code.
- **Automated backup and tested recovery:** implement scheduled backups with retention and protected off-box copies, then run and record an isolated restore drill with date and outcome.
- **Current alert delivery:** export or configure current Grafana/Alertmanager notification settings and verify an alert reaches its destination; the repository has no Telegram configuration.
- **Reproducible Athena observability deployment:** import sanitized current Compose, Prometheus scrape, Loki and Alloy configs, then validate them against the host.
- **Persistent Hermes workload:** add deployable Kubernetes manifests for a real application, apply them, and record the resulting checks.
- **Configuration management with Ansible:** author and validate playbooks for a defined host baseline; Ansible is currently mentioned as future work only.
- **Repository-level alert coverage:** validate the retained rule and add any additional rules or Grafana alert provisioning required for the intended coverage; only one current reference Prometheus rule is present.
