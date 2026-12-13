# Native Hermes Alloy

Hermes runs Grafana Alloy 1.19.2 natively as `alloy.service`, executable `/usr/bin/alloy`, service account `alloy`, active configuration `/etc/alloy/config.alloy`, persistent state `/var/lib/alloy/data`. Host/Docker telemetry was preserved while Kubernetes/GitOps telemetry was added. This is distinct from Athena's Docker Alloy service.

Native Alloy host/Docker collection is shared telemetry. The operator verified the original native Alloy Docker logging configuration restored on 2026-12-13; project RBAC, credentials and renewal timers were removed. Kubernetes observer/scrape/log/renewal details below are preserved historical implementation evidence, not active requirements or recovery steps for the retained host baseline. Exact surviving script/drop-in files and post-restoration permissions were not supplied. See [verified project lifecycle](../project-validation.md).

## Startup, configuration and backups

At project acceptance the combined config was `root:alloy`, mode `0640`; the original Docker logging configuration was restored during teardown. `/etc/alloy/gitops.env` is `root:alloy`, `0640`, and supplies the nonsecret setting:

```dotenv
ATHENA_PROMETHEUS_REMOTE_WRITE_URL=http://10.10.10.10:9090/api/v1/write
```

`/etc/systemd/system/alloy.service.d/20-gitops.conf` loads that environment file. `/etc/systemd/system/alloy.service.d/10-tailscale-ready.conf` addresses startup failure when the configured listener IP was absent. Recorded behavior: After and Wants tailscaled, bounded wait for `100.91.200.31/32` (~60 seconds), `TimeoutStartSec=90`, restart on failure, `RestartSec=10`. Native config validation and service restart succeeded; cold boot remains untested. Exact drop-in bodies were not locally exported and SSH inspection failed, so these are behavioral records, not replacement unit text. The older checked-in ordering example is a December 6 snapshot and does not include these later controls.

Historical backups: `/root/alloy-gitops-backup/config.alloy`, `config.before-clusterip-fix.alloy`, `config.before-deploylab.alloy`. `/etc/alloy/config.deploylab-candidate.alloy` is a candidate, not the active file. Preserve them; never assume a candidate/backup contains the current complete host and Kubernetes pipelines.

## Observer identity and RBAC

Argo CD manages `argocd/alloy-observer`, with token automount disabled, three Roles and three RoleBindings. The exact manifest is `observability/kubernetes/alloy-observer/alloy-observer-rbac.yaml` in the configuration repository:

| Namespace | Resources in core API group | Verbs |
|---|---|---|
| argocd | services | get, list, watch |
| gitops-dev | pods, services | get, list, watch |
| gitops-dev | pods/log | get |
| gitops-prod | pods, services | get, list, watch |
| gitops-prod | pods/log | get |

All bindings name the service account in `argocd`. Acceptance checks allowed required service/pod/log reads, denied argocd pods/logs, Secret access, pod create/delete, and kube-system pod listing. No ClusterRole is used by this observer. It is separate from Argo's own broader controller permissions and the operator identity.

Dedicated `/etc/alloy/hermes-observer.kubeconfig` is `alloy:alloy`, `0600`, uses a TokenRequest-issued observer token with requested lifetime 24 hours, dedicated observer context and the cluster CA from existing configuration. It is not an administrative kubeconfig. Never print or commit its token/certificate contents.

## Token renewal

`/usr/local/sbin/renew-alloy-observer-token`, mode `0700`, runs as root. Recorded workflow: request a new 24-hour token, create a temporary kubeconfig under `/etc/alloy`, update credentials, set alloy ownership/0600, test service-list access as alloy, and atomically replace the observer kubeconfig.

`/etc/systemd/system/alloy-observer-renew.service` is a root oneshot requiring and ordered after k3s. Timer `/etc/systemd/system/alloy-observer-renew.timer`:

```ini
OnCalendar=*-*-* 00,06,12,18:00:00
Persistent=true
```

These calendar hours are interpreted in the host's systemd timezone; successful scheduled runs were recorded on December 12, 2026 at 00:00, 06:00 and 12:00 UTC. Do not infer the host timezone solely from the timer expression.

`/etc/systemd/system/alloy-observer-renew.service.d/10-restart-alloy.conf`:

```ini
[Service]
ExecStartPost=/usr/bin/systemctl try-restart alloy.service
```

Alloy stayed operational and telemetry continued after three observed renewals. Cold boot and expired-token recovery remain untested.

## Authentication hardening review

The live renewal script and directory permissions could not be inspected here. Recorded ownership allows alloy to write its kubeconfig; the script's exact handling of that input is unverified. Review whether root processes that alloy-writable kubeconfig, whether temporary paths under `/etc/alloy` are writable by alloy, whether any kubeconfig exec plugin could execute across the privilege boundary, and whether token values appear in command arguments. Root-owned input configuration, safe temporary-file creation and token transport without exposed arguments are proposed later improvements, not implemented controls. No fully hardened renewal claim is supported.

See [observability](../observability.md), [troubleshooting](../runbooks/observability-troubleshooting.md), and [recovery](../disaster-recovery.md).
