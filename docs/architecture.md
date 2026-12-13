# Permanent HomeLab architecture

HomeLab is permanent infrastructure for learning, experimentation and testing. Apollo provides virtualization, resources, networking and local VM backups for Hermes and Athena. Artemis is the Arch Linux administrative workstation using fish, SSH/Git and Tailscale. Hestia remains preserved in historical records; former CT101 must not be confused with Hermes QEMU VM101.

The diagram shows shared infrastructure capabilities. k3s is the Kubernetes experimentation environment; Floci is an on-demand AWS emulator. It does not require a permanent application deployment in either environment.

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
        Floci["On-demand Docker Floci<br/>shared emulator API :4566"]
        HAgents["Native Alloy / existing exporters<br/>host and Docker telemetry"]
      end
      subgraph Athena["Athena VM102 · central observability"]
        Prometheus["Prometheus / existing exporters"]
        Grafana["Grafana :3001"]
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
| Hermes | Shared k3s/Docker experimentation capacity, on-demand Floci and host telemetry |
| Artemis | Administration, development, GitHub operations and Terraform validation |

## Temporary project validation

The Kubernetes GitOps Platform, DeployLab and AWS Infrastructure Automation Platform are independent projects temporarily validated on shared HomeLab resources. Their workloads, project Argo deployment, namespaces, ingress names, NodePorts, emulated application stacks and project telemetry are documented in the separate [temporary project environment inventory and topology](project-validation.md). They are excluded from this permanent architecture.

Kubernetes project teardown is **pending**, not completed. This classification changes documentation only; installed project resources and host dependencies must remain accounted for until separately reviewed removal is executed and verified. Historical acceptance evidence and operational lessons remain available.

See [infrastructure inventory](infrastructure.md), [shared network/services](networking.md), [configuration lifecycle inventory](configuration-exports.md), [observability](observability.md) and [recovery](disaster-recovery.md). There is no node-level HA, off-host backup or tested full-VM recovery guarantee.
