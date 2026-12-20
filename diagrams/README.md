# HomeLab Mermaid diagrams

Six current standalone diagrams mirror embedded guides. They use logical names without private addresses or resource identifiers and describe the retained design against December 20, 2026 closeout evidence, not current service health.

| Diagram | Embedded source / scope |
|---|---|
| [Architecture](architecture.mmd) | [Architecture](../docs/architecture.md): physical failure domain, shared platform and separately owned persistent Floci/project workload |
| [Networking](networking.mmd) | [Networking](../docs/networking.md): approved access, host guards and narrow accepted Android Grafana exception |
| [Metrics](metrics-flow.mmd) | [Observability](../docs/observability.md): exporters and native Floci observer scraped by existing Prometheus; remote-write disabled |
| [Logging](logging-flow.mmd) | [Observability](../docs/observability.md): sanitization, persistent spool and existing Alloy/Loki; scoped gaps/deferred events |
| [Alerting](alerting-flow.mmd) | [Observability](../docs/observability.md): shared Prometheus versus Floci Grafana rules and dated Telegram evidence |
| [Recovery](recovery-flow.mmd) | [Recovery](../docs/disaster-recovery.md): untested VM/host recovery versus accepted controlled Floci restart |

[Project validation](project-validation.mmd) is preserved unchanged as historical project acceptance topology. Its retired workloads/NodePorts/remote-write and earlier operational identifiers are not current inventory or approved public export. Historical diagram archives and dated incident diagrams remain unchanged. Use a separate privacy review before republishing them.

Update each current embedded/source pair together. Link/parity checks do not substitute for Mermaid syntax validation or rendering; record validation limits explicitly.
