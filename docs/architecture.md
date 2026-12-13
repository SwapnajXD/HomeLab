# Permanent HomeLab architecture

HomeLab is permanent infrastructure for learning, experimentation and testing. Apollo provides virtualization, resources, networking and local VM backups for Hermes and Athena. Artemis is the Arch Linux administrative workstation using fish, SSH/Git and Tailscale. Hestia remains preserved in historical records; former CT101 must not be confused with Hermes QEMU VM101.

The diagram shows shared infrastructure capabilities. k3s and the retained Argo CD service provide Kubernetes experimentation capacity. Floci is installed but stopped; its AWS project lifecycle remains separate. It does not require a permanent application deployment in either environment.

```mermaid
flowchart TB
    Artemis["Artemis<br/>Administrative workstation"] -->|SSH / Tailscale| Apollo
    Artemis -->|SSH / Kubernetes API over Tailscale| Hermes
    Artemis -->|Tailscale Grafana access| Grafana
    subgraph Apollo["Apollo · Proxmox VE · one physical failure domain"]
      Bridge["Private bridge / routing<br/>10.10.10.1/24"]
      Backups[("Separate local disk<br/>VM backups · not off-host")]
      subgraph Hermes["Hermes VM101 · shared experimentation server"]
        K3s["Single-node k3s / SQLite<br/>Traefik and cluster components"]
        Argo["Argo CD retained operational<br/>project Applications/AppProjects removed"]
        Floci["Docker Floci installed, stopped<br/>AWS project lifecycle separate"]
        HAgents["Native Alloy Docker logging restored<br/>existing host / Docker exporters"]
      end
      subgraph Athena["Athena VM102 · central observability"]
        Prometheus["Prometheus: eight shared targets healthy<br/>guarded LAN endpoint retained<br/>remote-write receiver disabled"]
        Grafana["Grafana :3001<br/>project dashboard retained for interviews"]
        Loki["Loki / Docker Alloy"]
      end
      Bridge --- Hermes
      Bridge --- Athena
      Hermes -.->|VM backup| Backups
      Athena -.->|VM backup| Backups
    end
    HAgents -->|host / Docker metrics| Prometheus
    HAgents -->|host Docker logs| Loki
    Prometheus --> Grafana
    Loki --> Grafana
```

| System | Permanent infrastructure responsibility |
|---|---|
| Apollo | VM lifecycle, allocation, private networking and local backups |
| Athena | Central metrics, logs and dashboards for the lab, existing telemetry services |
| Hermes | Shared k3s/Argo CD/Docker experimentation capacity and restored native Alloy Docker logging; Floci installed but stopped |
| Artemis | Administration, development, GitHub operations and Terraform validation |

## Temporary project validation

The Kubernetes GitOps Platform, DeployLab and AWS Infrastructure Automation Platform are independent projects temporarily validated on shared HomeLab resources. Their workloads, project Argo Applications/AppProjects, namespaces, ingress names, NodePorts, emulated application stacks and project telemetry are documented in the separate [temporary project environment inventory and topology](project-validation.md). They are excluded from this permanent architecture.

GitOps Platform and DeployLab teardown was **verified complete on 2026-12-13** in the operator-supplied report. Project pods, Applications/AppProjects, NodePorts, RBAC/credentials/renewal timers and Hermes project firewall rules were removed. Empty project namespaces were retained for future deployment. Shared infrastructure remains operational; historical acceptance evidence and lessons remain separate. This update records that verification without performing live operations.

See [infrastructure inventory](infrastructure.md), [shared network/services](networking.md), [configuration lifecycle inventory](configuration-exports.md), [observability](observability.md) and [recovery](disaster-recovery.md). There is no node-level HA, off-host backup or tested full-VM recovery guarantee.
