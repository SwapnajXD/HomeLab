# Dedicated firewall recovery

Scope: GitOps Platform and DeployLab teardown was verified complete on 2026-12-13. Project NodePorts, RBAC, credentials, renewal timers and Hermes project firewall rules were removed; original Alloy Docker logging was restored. Project-specific instructions below are historical and must not be used to re-enable removed integration. Athena's guarded Prometheus LAN endpoint remains, with remote-write disabled; shared telemetry checks still apply. See [verified resource lifecycle](../project-validation.md).


**Planned, service-impacting and untested. Do not execute as part of this documentation update.** Keep console access and preserve current dedicated-table configuration before later recovery work. Do not flush the global ruleset, enable the default nftables service blindly, or remove Docker/Tailscale-managed chains.

## Hermes — removed project guard, historical recovery procedure

1. Inspect `sudo nft list table inet gitops_nodeport_guard`, guard status, actual service NodePorts and k3s dependency. Compare exact rules with [recorded installed text](../security.md#hermes-nodeport-guard), not table existence alone.
2. Review `/etc/nftables.d/gitops-nodeport-guard.nft` and unit/drop-in against the saved/recorded version. Restore reviewed file ownership/mode after checking the host (not documented as known). Validate with `sudo nft -c -f /etc/nftables.d/gitops-nodeport-guard.nft`.
3. If the table is missing, a later authorized load of that file restores the dedicated table. If it exists with wrong rules, plan a deliberate dedicated-table replacement with an exposure-safe transition. The oneshot's existence check will not correct wrong rules. No generic delete/reload recipe is assumed safe for all current states.
4. If unit/drop-in files changed, daemon-reload is required. Check enabled state and k3s Requires/After without restarting k3s. Do not treat this as a cold-boot test.
5. Verify Tailscale HTTP access, actual NodePorts, and authorized non-Tailscale test plus counter changes. Confirm existing Traefik and cluster access still behave as intended. Post-deployment LAN rejection was not established in recorded acceptance.

## Athena

1. Inspect `sudo nft list table inet prometheus_guard`, `sudo systemctl cat prometheus-guard.service`, `sudo systemctl cat docker.service`, and actual Docker network `telemetry_telemetry-net` bridge/subnet. The exact rule/unit/drop-in files are not exported locally; obtain and review the real host files before making changes.
2. Preserve the dedicated table and host files to restricted recovery storage. Select the actual known-good file; do not synthesize rules from a prose summary. Verify interface/bridge assumptions, then run `sudo nft -c -f /etc/nftables.d/prometheus-guard.nft` before any authorized application.
3. Recover only the dedicated table/service dependency through a reviewed plan. Stopping the guard removes its table; stopping/restarting it can create an exposure interval and impact dependent services. Do not restart Docker merely to test the dependency. Keep `nftables.service` global handling disabled unless a separate whole-host firewall design is reviewed.
4. Verify Hermes remote-write, internal Grafana datasource, tailnet refusal, and rule counters. Unauthorized LAN rejection/reboot persistence remain separate untested checks. Preserve original telemetry volumes and Docker/Tailscale chains.

Both guards depend on their configured hooks and network identities. A service marked enabled is configured persistence, not proof of successful cold boot. See [security](../security.md), [dependencies](../configuration-exports.md), and [observability troubleshooting](observability-troubleshooting.md).
