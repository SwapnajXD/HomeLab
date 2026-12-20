# Networking and restricted access

Apollo routes/NATs the private VM network hosting Hermes and Athena. Tailscale supplies approved overlay paths; neither overlay membership nor a private bind alone establishes authorization. Exact addresses, tailnet/device identities, source sets, bridge IDs and rendered rules are held in private operational inventory.

Latest access acceptance closed December 20, 2026. No reachability or firewall test was repeated here.

```mermaid
flowchart TB
    Router["Router / uplink"] --- Apollo["Apollo: routing / NAT"]
    Apollo --- Bridge["Private VM network"]
    Bridge --- Hermes["Hermes: cluster / Docker / Floci"]
    Bridge --- Athena["Athena: central observability"]
    Artemis["Artemis: approved administration"] --> Policy["Approved Tailscale policy"]
    Android["Approved Android device"] --> Policy
    Policy -->|authorized management paths| Apollo
    Policy -->|authorized management paths| Hermes
    Policy --> Mobile["Athena persistent narrow IPv4 Grafana exception"]
    Mobile -->|original Grafana publication / translated container path| Grafana["Grafana"]
    Athena -->|approved source / scrape| GuardH["Hermes observer guard"]
    GuardH --> Observer["Native Floci observer"]
    Producers["Approved log producers"] --> GuardA["Athena monitoring guard"]
    GuardA --> Loki["Loki"]
    GuardA -->|approved operators only| Alloy["Alloy interface"]
    PromGuard["Retained Athena Prometheus guard"] --- Athena
    Limits["No broad mobile Loki / Alloy exception; IPv6 baseline limitations retained"] -.-> Mobile
```

## Logical service and port inventory

Port numbers identify service interfaces, not proof of a currently open listener. Use private inventory for actual bind addresses and approved sources. Historical snapshots may publish more broadly and must not be deployed as current configuration.

| Host | Service / recorded TCP interface | Access and lifecycle boundary |
|---|---|---|
| Apollo | SSH 22, Proxmox UI 8006, exporter 9100; earlier rpcbind 111 observation | Existing host services; current listeners/exposure unverified |
| Hermes | SSH 22; Kubernetes API 6443 | Approved administrative paths; API TLS identity must match private endpoint inventory |
| Hermes | Traefik HTTP 80 / HTTPS 443 | Shared cluster ingress; no application TLS acceptance inferred; actual ServiceLB/NodePorts need current inventory |
| Hermes | Floci API 4566 and historical frontend host 8081 | Persistent supervised runtime; accepted private/loopback binds and Floci-specific source restrictions, not broad tailnet access |
| Hermes | Floci helper/range publications | Exact accepted ports, purpose and network attachments remain private; old ranges are not a current map |
| Hermes | Native Floci observer metrics | Private endpoint restricted to Athena; actual chosen port belongs in private inventory |
| Hermes | Native Alloy interface 12345, Node Exporter 9100, cAdvisor 8080 | Shared telemetry; verify current bind and process ownership |
| Athena | Grafana host 3001 translated to container 3000 | Approved operators plus accepted narrow Android IPv4 exception; retain Grafana authentication |
| Athena | Prometheus 9090 | Existing guarded endpoint/internal datasource; remote-write receiver remains disabled |
| Athena | Loki 3100 | Approved log producers only; mobile Grafana exception does not authorize Loki |
| Athena | Alloy 12345 | Approved operators only; no mobile exception |
| Athena | Node Exporter 9100, cAdvisor 8080, Proxmox Exporter 9221; Glances host networking | Recorded supporting services; actual exposure/Glances port unverified |

## Persistent guard boundaries

Hermes's native observer guard allows the approved Athena source. Athena's monitoring guard protects native INPUT and Docker-forwarded paths, with separate producer/operator sources and IPv4/IPv6 treatment. The retained Prometheus guard is independent; preserve its bridge/interface assumptions and dependency. Docker network recreation can invalidate recorded bridge identities.

The accepted Android exception is limited to Grafana over the approved Tailscale IPv4 path, covering host publication and the original-destination-checked DNAT/container path. It does not expand operator/log source sets, permit direct arbitrary container access or add an IPv6/LAN exception. Pre-existing IPv6 Grafana unavailability remains a baseline limitation, not a new completed feature.

The approved policy export matched the reviewed candidate at historical acceptance. Effective policy and host guards jointly constrain access; a closed listener or timeout is not proof of policy denial. Current enforcement and successful boot remain unverified. See [security](security.md).

## Retired project access

The four GitOps application NodePorts, project routes and Hermes project guard were retired December 13. Do not use old URLs as current service checks or restore a guard merely because it appears in historical documentation. Future project redeployment needs its own reviewed access plan and current capacity/ownership review; see [project lifecycle](project-validation.md).
