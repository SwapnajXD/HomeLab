# HomeLab Mermaid diagrams

Current standalone sources mirror the embedded diagrams in the guides. Permanent infrastructure diagrams exclude independent project workloads. The separate project validation diagram preserves the historical acceptance topology; GitOps/DeployLab teardown was operator-verified complete on 2026-12-13. Permanent diagrams reflect retained Argo CD/shared infrastructure and stopped Floci; the historical validation diagram remains unchanged. None of these diagrams is a continuous live check. Arrows indicate labelled traffic or dependencies; dashed recovery/notification edges identify planned or unverified behavior.

| Diagram | Scope / embedded guide |
|---|---|
| [Architecture](architecture.mmd) | [Architecture](../docs/architecture.md): permanent Apollo VMs/local backups, Artemis, retained k3s/Argo CD/Traefik, Floci installed but stopped, restored Docker logging and shared telemetry |
| [Networking](networking.mmd) | [Networking](../docs/networking.md): private bridge/NAT, Tailscale and API |
| [Metrics](metrics-flow.mmd) | [Observability](../docs/observability.md): permanent host/Docker exporters and central Prometheus/Grafana |
| [Logging](logging-flow.mmd) | [Observability](../docs/observability.md): shared Docker log collection to Loki |
| [Alerting](alerting-flow.mmd) | [Observability](../docs/observability.md): existing infrastructure InstanceDown rule; notification tests unverified |
| [Recovery](recovery-flow.mmd) | [Recovery](../docs/disaster-recovery.md): planned shared VM/SQLite recovery; project restoration is conditional |
| [Temporary project validation](project-validation.mmd) | [Project lifecycle](../docs/project-validation.md): historical Argo/GitOps/DeployLab workloads, NodePorts, project telemetry and emulator validation; excluded from permanent architecture |

Preserve [historical diagram archive](../archive/documentation/diagrams/) and embedded diagrams in dated incidents as historical records. Update each current embedded/source pair together. Mermaid syntax rendering is separate from text parity/link checking.
