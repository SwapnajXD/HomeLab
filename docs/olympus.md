# Olympus infrastructure dashboard — optional future deployment

Olympus remains a proposed lightweight infrastructure overview; deployment is not confirmed. It is separate from both the retired V1 Dashboard API and the completed temporary GitOps/DeployLab demonstrations. Those historical applications mean Olympus should not be advertised as the first application ever deployed on Hermes.

Grafana remains the detailed metrics/log interface. A future Olympus design should use server-side access to approved Proxmox, Prometheus, Loki and Kubernetes interfaces, preserving private API/credential boundaries and current project integrations. Historical host directory scaffolding is not deployed desired state.

Any build/deployment, ingress, secrets, resource/persistence policy, telemetry, rollback and recovery work requires its own scope. D2Bus remains another later candidate. See [roadmap](roadmap.md), [lifecycle](project-validation.md) and [canonical status](STATUS.md).
