# HomeLab architecture

The platform sits on one Proxmox host. Apollo provides VM lifecycle, resources and local backups for Hermes and Athena. Artemis is the Arch Linux administrative workstation (fish shell), used for GitHub, Terraform validation, application development, SSH administration and Tailscale browser access. It is not an infrastructure server. Hestia remains in historical documentation as a former host/service; its records are preserved and must not be confused with current Hermes VM 101.

```mermaid
flowchart LR
  Artemis["Artemis<br/>Arch Linux / fish<br/>admin workstation"]
  GitHub["GitHub<br/>app + config + infra repositories"]
  Apollo["Apollo<br/>Proxmox VE"]
  Backups[("Storage disk<br/>local VM backups")]
  subgraph Hermes["Hermes VM 101 · 10.10.10.11 · 100.91.200.31"]
    K3s["Single-node k3s"]
    Argo["Argo CD"]
    Traefik["Traefik ingress"]
    Dev["gitops-dev<br/>GitOps app + DeployLab"]
    Prod["gitops-prod<br/>GitOps app + DeployLab"]
    Guard["nftables NodePort guard<br/>tailscale0 allow / other local ingress drop"]
    AlloyH["Native Alloy<br/>metrics + pod logs"]
    Floci["Docker Floci<br/>API 4566 · ALB 8081"]
    K3s --> Argo
    K3s --> Traefik
    K3s --> Dev
    K3s --> Prod
    Guard -->|application traffic| Dev
    Guard -->|application traffic| Prod
  end
  subgraph Athena["Athena VM 102 · 10.10.10.10 · 100.93.224.83"]
    PGuard["Prometheus nftables guard"]
    Prom["Prometheus"]
    Graf["Grafana :3001"]
    Loki["Loki"]
    Prom --> Graf
    Loki --> Graf
    PGuard -.->|filters| Prom
  end
  Apollo --> Hermes
  Apollo --> Athena
  Apollo -->|backup management| Backups
  Hermes -.->|VM backup| Backups
  Athena -.->|VM backup| Backups
  Artemis -->|"Administrative traffic: Tailscale / SSH / API"| Hermes
  Artemis -->|"Tailscale browser access"| Graf
  GitHub -->|"GitOps reconciliation: read-only repo access"| Argo
  AlloyH -->|"Metrics: LAN remote-write :9090"| Prom
  AlloyH -->|"Logs: Loki push :3100"| Loki
  Traefik --> Dev
  Traefik --> Prod
  Artemis -->|"Application traffic: Tailscale 30080–30083"| Guard
  Artemis -->|"Emulator traffic: API 4566 / ALB 8081"| Floci
```

Traffic classes: administrative access uses the existing Tailscale/SSH paths; application traffic enters through existing Traefik ingress or the four guarded NodePorts; metrics travel from native Hermes Alloy over the LAN to Athena Prometheus remote-write; Kubernetes logs travel from Alloy to Athena Loki; Argo CD polls the GitOps repository with read-only access; Apollo writes guest backups to its local separate disk. The NodePort firewall does not make all cluster or Traefik access Tailscale-only.

| Host | Responsibility | State |
|---|---|---|
| Apollo | Proxmox, VM lifecycle, resource allocation, local VM backups | One physical failure domain; see [Apollo](../infrastructure/apollo/README.md) |
| Athena | Central Prometheus, Grafana, Loki | Existing Docker Compose observability stack; see [Athena](../infrastructure/athena/README.md) |
| Hermes | Single-node k3s, Argo CD, workloads, native Alloy, Floci | See [Hermes](../infrastructure/hermes/README.md) |
| Artemis | Administration and development | Workstation only |

See [network and ports](networking.md), [Kubernetes](kubernetes.md), [observability](observability.md), [configuration inventory](configuration-exports.md), and [recovery](disaster-recovery.md). Acceptance-era state is not continuous monitoring.
