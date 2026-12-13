# HomeLab Mermaid diagrams

Current standalone sources mirror the embedded diagrams in the guides. Permanent infrastructure diagrams exclude independent project workloads. The separate project validation diagram preserves the historical acceptance topology; Kubernetes project teardown is pending and has not been executed. None of these diagrams is a continuous live check. Arrows indicate labelled traffic or dependencies; dashed recovery/notification edges identify planned or unverified behavior.

| Diagram | Scope / embedded guide |
|---|---|
| [Architecture](architecture.mmd) | [Architecture](../docs/architecture.md): permanent Apollo VMs/local backups, Artemis, shared k3s/Traefik and on-demand Floci, existing telemetry |
| [Networking](networking.mmd) | [Networking](../docs/networking.md): private bridge/NAT, Tailscale and API |
| [Metrics](metrics-flow.mmd) | [Observability](../docs/observability.md): permanent host/Docker exporters and central Prometheus/Grafana |
| [Logging](logging-flow.mmd) | [Observability](../docs/observability.md): shared Docker log collection to Loki |
| [Alerting](alerting-flow.mmd) | [Observability](../docs/observability.md): existing infrastructure InstanceDown rule; notification tests unverified |
| [Recovery](recovery-flow.mmd) | [Recovery](../docs/disaster-recovery.md): planned shared VM/SQLite recovery; project restoration is conditional |
| [Temporary project validation](project-validation.mmd) | [Project lifecycle](../docs/project-validation.md): historical Argo/GitOps/DeployLab workloads, NodePorts, project telemetry and emulator validation; excluded from permanent architecture |

Preserve [historical diagram archive](../archive/documentation/diagrams/) and embedded diagrams in dated incidents as historical records. Update each current embedded/source pair together. Mermaid syntax rendering is separate from text parity/link checking.
