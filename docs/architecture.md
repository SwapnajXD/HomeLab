# Olympus HomeLab V2 architecture

This is a documented single-host lab topology. State reflects dated operator output and project records, not a continuous service guarantee.

```mermaid
flowchart TB
    Artemis["Artemis — SSH / Git / kubectl"] --> Tailnet["Tailscale management"]
    subgraph Apollo["Apollo — Proxmox VE / 16 GiB RAM"]
      Bridge["vmbr0 — 10.10.10.1/24"]
      Storage["Local VM and backup storage"]
      subgraph Athena["Athena VM 102 — 2 vCPU / 2 GiB / 32 GiB disk"]
        Metrics["Prometheus / Grafana / Loki"]
        Agents["Alloy / Node Exporter / cAdvisor / exporters"]
      end
      subgraph Hermes["Hermes VM 101 — 4 vCPU / 6 GiB / 32 GiB disk"]
        K3s["Single-node K3s — no persistent app workload"]
        Floci["Floci — on-demand Docker Compose"]
        HAgents["Alloy / Node Exporter / cAdvisor"]
      end
      Storage --> Athena
      Storage --> Hermes
      Bridge --> Athena
      Bridge --> Hermes
    end
    HAgents -->|Host and Docker telemetry| Metrics
    K3s -.->|Kubernetes metrics and containerd logs not collected| Metrics
    Tailnet --> Apollo
    Tailnet --> Athena
    Tailnet --> Hermes
```

| System | Responsibility | Recorded state |
|---|---|---|
| Apollo | Virtualization, local storage, routing/NAT | Proxmox VE 9.2.0; single physical host; power reliability unresolved |
| Athena | Metrics, dashboards and logs | Ubuntu 24.04.5, VM 102; disk repaired Dec 6; telemetry services recovered |
| Hermes | Kubernetes learning cluster and on-demand Floci | Ubuntu 24.04.5, VM 101; K3s `v1.36.4+k3s1`, single node |
| Artemis | Remote administration | SSH, Git and `kubectl` over Tailscale |

Athena and Hermes guests share Apollo's compute, storage and power boundary. The environment has no HA or independent recovery site. Hermes host and Docker telemetry reaches Athena; Kubernetes/containerd telemetry remains a gap. The proposed [Olympus dashboard](olympus.md) is not deployed.

See [infrastructure](infrastructure.md), [networking](networking.md), [Kubernetes](kubernetes.md), [observability](observability.md), [recovery](disaster-recovery.md), and the [roadmap](roadmap.md).
