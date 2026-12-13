# Networking and access

See [architecture](architecture.md) for the permanent infrastructure flow and [security](security.md) for firewall scope. Values below are recorded snapshots, not a live exposure audit.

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

## Shared infrastructure service and port inventory

| Host | TCP port | Purpose | Recorded access path / evidence |
|---|---|---|---|
| Apollo | 22, 8006, 111, 9100 | SSH, Proxmox UI, rpcbind, exporter | Earlier listeners; external reachability untested |
| Hermes | 22 | SSH | Existing administrative access, `ssh ops@hermes` |
| Hermes | 80 | Traefik HTTP ingress | Existing ingress, Host headers select route |
| Hermes | 443 | Traefik HTTPS ingress | ServiceLB recorded; TLS application acceptance not established |
| Hermes | 6443 | Kubernetes API | Artemis endpoint `https://100.91.200.31:6443`, matching TLS SAN reported |
| Hermes | 4566 | Floci API configuration | Floci installed but stopped; historical endpoint `http://hermes:4566`, not verified active |
| Hermes | 8081 | Floci HTTP frontend configuration | Floci stopped; recorded mapping `8081:80` is historical, not active application access |
| Hermes | 6379–6399, 7001–7099, 9200–9299 | Additional Floci published ranges | Floci stopped; previously reported ranges, exact current mappings/purposes unexported |
| Hermes | 32171, 31989 | Traefik NodePorts | Historical inspection; port/protocol assignment not established here |
| Hermes | 12345 | Native Alloy HTTP | Recorded Tailscale bind `100.91.200.31:12345` |
| Hermes | 9100, 8080 | Node Exporter, cAdvisor | Existing Prometheus scrape targets over Tailscale |
| Athena | 3001 | Grafana (container 3000) | `http://100.93.224.83:3001` browser access verified |
| Athena | 9090 | Prometheus | Guarded Prometheus LAN endpoint and internal Docker access retained; remote-write receiver disabled on 2026-12-13 |
| Athena | 3100 | Loki | Existing Compose publish; Hermes LAN log push |
| Athena | 12345, 9100, 8080, 9221 | Alloy, Node Exporter, cAdvisor, Proxmox Exporter | Published in Dec 6 Compose snapshot; current restrictions not independently audited |
| Athena | Unrecorded | Glances | Compose uses host networking; no port inferred |

Athena network `telemetry_telemetry-net` was observed as subnet `172.18.0.0/16`, bridge `br-750e7271fbc0`. The bridge identifier can change if the network is recreated. Grafana uses `http://prometheus:9090` internally; the existing Loki datasource remains on Athena infrastructure.

## Temporary project ports and routes

The four GitOps/DeployLab NodePorts (30080–30083), their observed ClusterIPs and ingress hostnames are excluded from the permanent service inventory. Their [separate project access inventory](project-validation.md#recorded-project-access-inventory) preserves acceptance values and the Argo refresh lesson. `dev`/`prod` are project environments, not permanent HomeLab services.

The 2026-12-13 operator verification confirms all four project NodePorts and Hermes project firewall rules removed. k3s, Argo CD, Traefik, Docker and Tailscale remain operational. Athena's guarded Prometheus LAN endpoint was retained with remote-write disabled. Floci is installed but stopped. The [historical firewall record](security.md) and [configuration lifecycle inventory](configuration-exports.md) preserve the earlier design without implying those project rules remain active.

Older Hestia DNAT/interface details remain historical. Tailnet IPs are private operational identifiers. The former NodePort guard and retained Prometheus guard do not establish that every service or the whole cluster is Tailscale-only.
