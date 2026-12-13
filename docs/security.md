# Security boundaries and firewall configuration

This page records configured controls and acceptance evidence. It does not establish penetration-tested security or a production certification. [Kubernetes](kubernetes.md) covers GitHub governance, AppProjects and workload controls; [Alloy](services/alloy.md) covers observer authentication and privilege-boundary concerns.

## Infrastructure and project scope

Shared host, Docker/Tailscale and central telemetry security remain permanent operational concerns. Operator verification on 2026-12-13 confirms project NodePorts, RBAC, credentials, renewal timers and Hermes project firewall rules removed. Athena's guarded Prometheus LAN endpoint remains; the remote-write receiver is disabled. The Hermes guard/observer implementation below is historical evidence, not a rule or credential to reinstall. Exact remaining systemd/drop-in file contents were not supplied. See [verified teardown and retained resources](project-validation.md).

## Hermes NodePort guard

Historical implementation, superseded by removal of the project NodePorts and Hermes firewall rules on 2026-12-13. Installed before enabling TCP 30080–30083, `/etc/nftables.d/gitops-nodeport-guard.nft` filters incoming local-node traffic before Kubernetes destination NAT. Exact installed text from the supplied acceptance record:

```nft
table inet gitops_nodeport_guard {
    chain prerouting {
        type filter hook prerouting priority -110; policy accept;
        iifname "tailscale0" tcp dport 30080-30083 counter accept
        fib daddr type local tcp dport 30080-30083 counter drop
    }
}
```

`/etc/systemd/system/gitops-nodeport-guard.service`:

```ini
[Unit]
Description=GitOps Tailscale-only NodePort firewall
Before=k3s.service
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/usr/sbin/nft list table inet gitops_nodeport_guard >/dev/null 2>&1 || /usr/sbin/nft -f /etc/nftables.d/gitops-nodeport-guard.nft'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/k3s.service.d/20-nodeport-guard.conf`:

```ini
[Unit]
Requires=gitops-nodeport-guard.service
After=gitops-nodeport-guard.service
```

Historical activation commands (service-impacting; recorded only, not executed here):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gitops-nodeport-guard.service
sudo systemctl status gitops-nodeport-guard.service --no-pager
```

Enabled, active (exited), successful execution were recorded; k3s was not restarted. Initial counters: 7 allowed Tailscale packets and 12 dropped non-Tailscale packets. Artemis connectivity worked. Athena LAN requests timed out before the NodePorts were deployed. The sibling project acceptance explicitly leaves post-deployment LAN rejection unverified; the initial timeout does not prove it. Cold-boot persistence is untested.

Read-only inspection and dry-run configuration validation:

```bash
sudo nft -c -f /etc/nftables.d/gitops-nodeport-guard.nft
sudo nft list table inet gitops_nodeport_guard
```

Limits: four incoming NodePorts only; existing Traefik ingress, in-cluster ClusterIP access and host-local OUTPUT paths are unaffected. Tailnet access still depends on tailnet policy. The service checks table existence rather than exact rules; another firewall reload could remove the table. Do not flush the global ruleset to repair this guard.

## Athena Prometheus guard

`/etc/nftables.d/prometheus-guard.nft`, table `inet prometheus_guard`, was installed after inspecting Docker/Tailscale forwarding. UFW was inactive, iptables used nf_tables, and Tailscale forwarding rules preceded DOCKER-USER. Docker NAT requires attention to forwarding rather than only host INPUT.

Recorded behavior: forward hook priority -10, policy accept; permit traffic from `ens18` to `br-750e7271fbc0` from `10.10.10.11` to TCP 9090; drop other non-bridge traffic forwarded toward that bridge on 9090. **Exact rule text is unavailable in local exports and live SSH inspection failed. Do not reconstruct an assumed equivalent from this prose.**

`/etc/systemd/system/prometheus-guard.service` is an enabled oneshot, ordered before Docker/tailscaled; ExecStart loads its dedicated file and ExecStop deletes its dedicated table. A Docker drop-in requires and orders Docker after the guard; its exact filename and text are unexported. `nftables.service` was disabled because global ruleset handling could disrupt Docker/Tailscale. Temporary iptables test restrictions were removed after guard installation.

Verified in acceptance: Hermes remote-write and Grafana internal datasource worked; Artemis tailnet connection to Athena 9090 was refused; guard allow counter increased. Unauthorized LAN rejection and reboot persistence remain untested. The bridge dependency can break on network recreation. Internal telemetry containers remain trusted; forwarded traffic filtering does not cover every local path. Stopping the guard removes its table. At acceptance, remote-write used the trusted LAN without application TLS/authentication; the receiver is now disabled while the guarded LAN endpoint remains.

## Credentials and remaining risks

Keep cluster tokens, observer kubeconfig, server token, private Git deploy keys, registry credentials and environment secrets outside Git. Argo read-only Git access and CI write access are separate. The application service accounts do not automount tokens. NetworkPolicy remains disabled. One physical host and a single Kubernetes node are failure boundaries.

Floci's Docker socket mount gives the emulator substantial Docker-daemon/host authority; emulator dummy credentials are never real AWS credentials. Existing telemetry Docker socket and privileged cAdvisor mounts also require host trust. Apollo's older power/storage reliability issues and Proxmox exporter credential exposure/rotation requirement remain documented in [incident records](history/) and [Athena](../infrastructure/athena/README.md).
