# HomeLab Mermaid diagrams

Current standalone sources mirror the embedded diagrams in the guides. They describe December 13 documentation/acceptance state, not continuous live checks. Arrows indicate labelled traffic or dependencies; dashed recovery/notification edges identify planned or unverified behavior.

| Diagram | Scope / embedded guide |
|---|---|
| [Architecture](architecture.mmd) | [Architecture](../docs/architecture.md): Apollo VMs/local backups, Artemis, k3s/Argo/workloads/Traefik/NodePorts/guard, native Alloy, Athena metrics/logs/firewall, Floci |
| [Networking](networking.mmd) | [Networking](../docs/networking.md): private bridge/NAT, Tailscale and API |
| [Metrics](metrics-flow.mmd) | [Observability](../docs/observability.md): existing exporters, service ClusterIP scrapes and per-pod DeployLab, LAN remote-write |
| [Logging](logging-flow.mmd) | [Observability](../docs/observability.md): preserved Docker collection plus Kubernetes API logs to Loki |
| [Alerting](alerting-flow.mmd) | [Observability](../docs/observability.md): source transfer/rule evaluation, notification tests unverified |
| [Recovery](recovery-flow.mmd) | [Recovery](../docs/disaster-recovery.md): correct QEMU archive, isolated VM/SQLite validation and deliberate cutover |

Preserve [historical diagram archive](../archive/documentation/diagrams/) and embedded diagrams in dated incidents as historical records. Update each current embedded/source pair together. Mermaid syntax rendering is separate from text parity/link checking.
