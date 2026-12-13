# Networking and access

See [architecture](architecture.md) for the complete platform flow and [security](security.md) for firewall scope. Values below are recorded snapshots, not a live exposure audit.

## Network topology

Apollo routes/NATs the private bridge `vmbr0` (`10.10.10.1/24`, no physical bridge port). The sanitized Apollo firewall source detects the default-route WAN and manages outbound MASQUERADE for `10.10.10.0/24`; supplied rules showed no DNAT. Router/WAN reachability was not tested. Earlier Apollo listener/firewall evidence included SSH 22, UI 8006, rpcbind 111 and exporter 9100 with ACCEPT filter policies and `disabled/running` Proxmox firewall status. Retain console access when planning any later policy change.

| Node | LAN/bridge address | Tailscale address |
|---|---|---|
| Apollo | `10.10.10.1` | `100.81.86.51` |
| Athena | `10.10.10.10` | `100.93.224.83` |
| Hermes | `10.10.10.11` | `100.91.200.31` |

```mermaid
flowchart TB
    Internet["Internet/router"] --- WAN["Apollo WAN — interface identifier redacted"]
    WAN --- NAT["Apollo IPv4 forwarding / MASQUERADE"]
    NAT --- Bridge["vmbr0 — 10.10.10.1/24<br/>bridge-ports none"]
    Bridge --- Athena["Athena VM 102<br/>10.10.10.10"]
    Bridge --- Hermes["Hermes VM 101 — enp6s18<br/>10.10.10.11/24 / gateway 10.10.10.1"]
    Artemis["Artemis — management workstation"] --> Tailnet["Tailscale management"]
    Tailnet -->|100.81.86.51| NAT
    Tailnet -->|100.93.224.83| Athena
    Tailnet -->|100.91.200.31:6443 — matching TLS SAN| Hermes
```

## Central service and port inventory

| Host | TCP port | Purpose | Recorded access path / evidence |
|---|---|---|---|
| Apollo | 22, 8006, 111, 9100 | SSH, Proxmox UI, rpcbind, exporter | Earlier listeners; external reachability untested |
| Hermes | 22 | SSH | Existing administrative access, `ssh ops@hermes` |
| Hermes | 80 | Traefik HTTP ingress | Existing ingress, Host headers select route |
| Hermes | 443 | Traefik HTTPS ingress | ServiceLB recorded; TLS application acceptance not established |
| Hermes | 6443 | Kubernetes API | Artemis endpoint `https://100.91.200.31:6443`, matching TLS SAN reported |
| Hermes | 4566 | Floci API | `http://hermes:4566`, existing emulator access |
| Hermes | 8081 | Floci emulated ALB HTTP | Host mapping `8081:80` |
| Hermes | 6379–6399, 7001–7099, 9200–9299 | Additional Floci published ranges | Reported ranges; exact live mappings/purposes not exported |
| Hermes | 30080 | GitOps Dev | Tailscale-protected NodePort |
| Hermes | 30081 | GitOps Prod | Tailscale-protected NodePort |
| Hermes | 30082 | DeployLab Dev | Tailscale-protected NodePort |
| Hermes | 30083 | DeployLab Prod | Tailscale-protected NodePort |
| Hermes | 32171, 31989 | Traefik NodePorts | Historical inspection; port/protocol assignment not established here |
| Hermes | 12345 | Native Alloy HTTP | Recorded Tailscale bind `100.91.200.31:12345` |
| Hermes | 9100, 8080 | Node Exporter, cAdvisor | Existing Prometheus scrape targets over Tailscale |
| Athena | 3001 | Grafana (container 3000) | `http://100.93.224.83:3001` browser access verified |
| Athena | 9090 | Prometheus | Host bind `10.10.10.10:9090:9090`; Hermes LAN remote-write plus internal Docker access |
| Athena | 3100 | Loki | Existing Compose publish; Hermes LAN log push |
| Athena | 12345, 9100, 8080, 9221 | Alloy, Node Exporter, cAdvisor, Proxmox Exporter | Published in Dec 6 Compose snapshot; current restrictions not independently audited |
| Athena | Unrecorded | Glances | Compose uses host networking; no port inferred |

Athena network `telemetry_telemetry-net` was observed as subnet `172.18.0.0/16`, bridge `br-750e7271fbc0`. The bridge identifier can change if the network is recreated. Grafana uses `http://prometheus:9090` internally; the existing Loki datasource remains on Athena infrastructure.

## Application access

| Application | Namespace | Observed ClusterIP | Service port | Tailscale URL |
|---|---|---|---:|---|
| GitOps Dev | gitops-dev | 10.43.126.63 | 80 | http://100.91.200.31:30080 |
| GitOps Prod | gitops-prod | 10.43.247.62 | 80 | http://100.91.200.31:30081 |
| DeployLab Dev | gitops-dev | 10.43.225.169 | 80 | http://100.91.200.31:30082 |
| DeployLab Prod | gitops-prod | 10.43.162.139 | 80 | http://100.91.200.31:30083 |

ClusterIPs are deployment-time observations and may change on service recreation. These direct URLs require neither hosts-file edits nor SSH tunnels. Existing Traefik ingress names remain `dev.gitops.lab`, `prod.gitops.lab`, `dev.deploylab.lab`, `prod.deploylab.lab`; clients can supply a Host header for checks without local DNS changes.

Configuration PR #27 introduced optional NodePort services: feature commit `de3f598`, merged main `5018b5e`, four trusted checks passed, no administrator bypass. Chart default is ClusterIP. Schema permits only ClusterIP/NodePort, requires nodePort for NodePort (30000–32767), and prohibits it for ClusterIP. No image rebuild/change or direct kubectl service mutation was used. A hard Argo refresh was needed after merge before actual services changed. See [operations](operations.md).

Older Hestia DNAT/interface details remain historical. Tailnet IPs are private operational identifiers. Neither the NodePort guard nor the Prometheus guard establishes that every service or the whole cluster is Tailscale-only.
