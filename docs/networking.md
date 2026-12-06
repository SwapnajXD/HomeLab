# Networking and access

Current facts below come from operator-supplied reports and snapshots dated 2026-12-06; they are not a firewall audit performed by this document.

## Topology

```text
Internet/router — Apollo WAN
                    │ routing/NAT
Apollo vmbr0: 10.10.10.1/24 (bridge-ports none)
             ┌──────┴──────┐
Athena 10.10.10.10     Hermes 10.10.10.11
Prometheus/Loki        K3s / Floci
             └── private bridge ──┘
Artemis and remote administration use Tailscale/SSH/kubectl.
```

Apollo's supplied `/etc/network/interfaces` snapshot shows `vmbr0` with no physical bridge port, static `10.10.10.1/24`, and IPv4 forwarding enabled. Its firewall script detects a default-route WAN and manages outbound MASQUERADE for `10.10.10.0/24`; the supplied source reports no port forwards. The script and service snapshots are in [`infrastructure/apollo/firewall`](../infrastructure/apollo/README.md).

The supplied Apollo firewall status was `disabled/running`; wildcard listeners included SSH 22, Proxmox UI 8006, rpcbind 111 and node exporter 9100. The observed iptables filter default policies were ACCEPT. This is a host exposure concern on the home network. Do not infer that the VMs' all-interface listeners are internet-exposed: Apollo's supplied firewall rules showed no DNAT, but end-to-end router/WAN reachability was not tested. Plan host firewall policy carefully with console access and allow rules in place before enabling enforcement.

## Private access

| Node | Private VM/LAN address | Tailscale address |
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

Hermes K3s API is configured for Artemis access at `https://100.91.200.31:6443`, with a matching TLS SAN reported. Hermes Alloy's HTTP listener is Tailscale-bound at `100.91.200.31:12345`; its Loki push endpoint now uses Athena's private bridge address `10.10.10.10:3100`. Hermes Netplan config sets the static bridge IP, Apollo gateway and public DNS resolvers.

Athena Compose publishes several service ports on all guest interfaces. The guest VM is attached to Apollo's private bridge, and no DNAT was shown in the supplied host rules. Access from LAN/tailnet and public reachability are distinct questions; no public scan or router configuration was supplied.

## Historical and privacy notes

Older Hestia DNAT rules and interface identifiers are preserved only in dated records. The Wi-Fi interface name can encode its MAC address; it is redacted in the current documentation. Tailscale `100.x` addresses identify private tailnet nodes and should be treated as operational identifiers, not public service endpoints.
