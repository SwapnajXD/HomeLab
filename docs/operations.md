# Operations guide

Current responsibilities: Apollo provides VMs/backups, Hermes provides shared k3s/Docker experimentation, on-demand Floci and native Alloy, Athena provides central Docker observability, Artemis provides administration. Hestia CT 101 and Athena VM 100 are retired; Hermes now uses QEMU VM 101 and Athena uses VM 102. Never replay archived commands by guest ID alone.

Run inspection commands on the named host. The inspection examples below are read-only. Procedures labelled service-impacting change state and were not executed by this documentation update. Check recent evidence, disk capacity, recovery points and console access before later maintenance. Keep credentials out of terminal captures and Git.

## Operational scope

HomeLab services support independent temporary projects. GitOps Platform and DeployLab teardown was verified complete on 2026-12-13. Shared k3s/Argo CD/Traefik/Docker/Tailscale remain operational; project pods, Applications/AppProjects, NodePorts, RBAC/credentials/renewal timers and Hermes project firewall rules were removed. Project namespace/Application/NodePort/endpoint checks below are historical procedures and are not expected to succeed for the removed environment. Use node/system health and shared telemetry checks for the retained infrastructure; do not redeploy or restore project integration merely to satisfy old checks. See [verified resource lifecycle](project-validation.md).

## Kubernetes health — Hermes

```bash
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get pods -A
sudo k3s kubectl get applications -n argocd
sudo k3s kubectl get svc -n gitops-dev
sudo k3s kubectl get svc -n gitops-prod
sudo k3s kubectl top nodes
sudo k3s kubectl top pods -A
sudo k3s kubectl get resourcequota,limitrange -n gitops-dev
sudo k3s kubectl get resourcequota,limitrange -n gitops-prod
sudo k3s kubectl get pv
sudo k3s kubectl get pvc -A
```

Compare desired replicas and immutable image references with reviewed environment values. During historical project acceptance, production had four workload pods and capacity for one additional surge; coordinate sequential production rollouts. Do not change quota or scale workloads merely to bypass a failed rollout. Argo CD must remain the deployment authority.

## Temporary project NodePort troubleshooting

1. Inspect actual services, rather than relying only on Argo's status badge:

```bash
sudo nft list table inet gitops_nodeport_guard
sudo systemctl status gitops-nodeport-guard.service --no-pager
sudo k3s kubectl get svc -n gitops-dev
sudo k3s kubectl get svc -n gitops-prod
sudo k3s kubectl -n argocd get applications -o wide
sudo k3s kubectl -n argocd get application deploylab-prod -o jsonpath='{.status.sync.revision}{"\n"}{.status.sync.status}{"\n"}{.status.health.status}{"\n"}'
```

2. Compare observed Argo revisions with the merged config revision and relevant chart/value files. Inspect Application conditions/events for repository, permission and sync errors. A Synced/Healthy badge can describe previously observed repository state.
3. From Artemis inspect `tailscale status` and `tailscale ping 100.91.200.31`; verify the intended HTTP URL. On Hermes inspect allow/drop counters, table contents, service state and configured dependency. Do not assume a browser failure is a firewall failure.
4. If the repository state is stale, request a hard refresh. **This mutates Argo Application metadata and can trigger automated reconciliation, pruning and workload changes; use only after reviewing desired Git state.** Historical PR #27 troubleshooting used:

```bash
for app in gitops-platform-dev gitops-platform-prod deploylab-dev deploylab-prod; do
    sudo k3s kubectl -n argocd annotate application "$app" \
        argocd.argoproj.io/refresh=hard --overwrite
done
```

5. Recheck actual service types, NodePorts, revisions and all six Applications, then HTTP/browser access. PR #27 initially remained Synced/Healthy while services were ClusterIP; hard refresh made all four NodePort and all six stayed Synced/Healthy. Artemis browser access was confirmed.

For a later authorized LAN rejection check from Athena (not performed here):

```bash
for port in 30080 30081 30082 30083; do
    curl --connect-timeout 3 --max-time 5 "http://10.10.10.11:$port/"
done
```

Correlate timeout results with guard drop-counter changes after NodePorts exist. Earlier pre-deployment timeouts alone are insufficient acceptance evidence.

## Temporary project endpoint checks — Artemis

Both application sources implement `/`, `/healthz`, `/readyz`, `/version`, `/metrics`. DeployLab additionally provides `/api/runtime`. Requests generate limited operational traffic/logs; no builds, scans or load tests are needed.

```bash
for port in 30080 30081 30082 30083; do
    for path in / /healthz /readyz /version /metrics; do
        curl --fail --silent --show-error --connect-timeout 3 --max-time 5 \
            "http://100.91.200.31:$port$path"
    done
done
curl --fail --silent --show-error http://100.91.200.31:30082/api/runtime
curl --fail --silent --show-error -H 'Host: prod.deploylab.lab' http://100.91.200.31/readyz
```

Match environment, release source and digest where exposed, not just status 200. For DeployLab `/` can return HTML or readiness JSON depending on Accept; 503 denotes not ready. Repeated requests can hit different replicas. Do not claim per-replica coverage from a load-balanced service check alone.

## Other operational guides

- [Alloy and Athena troubleshooting](runbooks/observability-troubleshooting.md): renewal, RBAC, discovery, metrics, logs, rules, dashboards.
- [Recovery](disaster-recovery.md): VM/SQLite, configurations, Git rollback and Floci recovery.
- [Firewall recovery](runbooks/firewall-recovery.md): dedicated tables and dependencies.
- [Configuration inventory](configuration-exports.md): paths, permissions, backup/reload dependencies.
- [Status and evidence gaps](STATUS.md): acceptance versus fresh verification.

Apollo hardware reliability, off-host backup and restore drills, notification testing, remaining sanitized exports and image pinning remain open. Existing incident records and archived V1 procedures are preserved as history, not current commands.
