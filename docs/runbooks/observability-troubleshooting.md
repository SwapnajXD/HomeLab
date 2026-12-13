# Observability troubleshooting

Scope: GitOps Platform and DeployLab teardown was verified complete on 2026-12-13. Project NodePorts, RBAC, credentials, renewal timers and Hermes project firewall rules were removed; original Alloy Docker logging was restored. Project-specific instructions below are historical and must not be used to re-enable removed integration. Athena's guarded Prometheus LAN endpoint remains, with remote-write disabled; shared telemetry checks still apply. See [verified resource lifecycle](../project-validation.md).


Run Hermes sections on Hermes and Athena sections on Athena. These inspections do not renew tokens, reload services or alter the firewall. Do not print environment values, kubeconfig contents, bearer tokens, container environment or private keys. Review logs for sensitive output before sharing.

## Hermes Alloy, startup and observer renewal — project-era procedures

```bash
sudo systemctl status alloy --no-pager
sudo journalctl -u alloy --since "1 hour ago" --no-pager
sudo systemctl status alloy-observer-renew.timer --no-pager
sudo systemctl list-timers alloy-observer-renew.timer
sudo journalctl -u alloy-observer-renew.service --no-pager
sudo systemctl show alloy -p After -p Wants -p Restart -p RestartUSec -p TimeoutStartUSec
ip -4 address show dev tailscale0
sudo stat -c '%U:%G %a %n' /etc/alloy /etc/alloy/config.alloy /etc/alloy/gitops.env /etc/alloy/hermes-observer.kubeconfig /usr/local/sbin/renew-alloy-observer-token
```

Check `100.91.200.31/32` availability and effective drop-ins for startup timeout/failure. The bounded Tailscale wait/restart configuration has not been cold-boot tested. Check journal timestamps and timer next/last runs before assuming a token expired. Requested token life is 24 hours; scheduled replacement every six hours should precede expiry but actual issued validity and successful replacement matter. HTTP 401 suggests authentication/expiry; 403 suggests RBAC; network/TLS errors are separate. Diagnose without decoding or printing tokens in shared output.

Read-only access probe using the dedicated kubeconfig and alloy identity:

```bash
sudo -u alloy k3s kubectl --kubeconfig=/etc/alloy/hermes-observer.kubeconfig -n argocd get services
```

If sudo cannot resolve k3s, obtain its actual path with `command -v k3s` and use that path. Do not substitute the administrative kubeconfig into Alloy. Before running any kubeconfig as root, inspect its trust/exec-plugin boundary; see [Alloy hardening gaps](../services/alloy.md#authentication-hardening-review).

RBAC checks with the administrative operator identity, impersonating the observer:

```bash
sudo k3s kubectl auth can-i list services -n argocd --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i list pods -n gitops-dev --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i get pods/log -n gitops-prod --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i list pods -n argocd --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i get secrets -n gitops-dev --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i create pods -n gitops-prod --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i delete pods -n gitops-prod --as=system:serviceaccount:argocd:alloy-observer
sudo k3s kubectl auth can-i list pods -n kube-system --as=system:serviceaccount:argocd:alloy-observer
```

First three should allow, remainder deny; also check dev/prod services/pods/logs against the [exact RBAC inventory](../services/alloy.md). If rules drift, use reviewed Git/Argo reconciliation; avoid widening observer permissions as a troubleshooting shortcut.

## Discovery and delivery

```bash
sudo k3s kubectl -n gitops-dev get services,pods -o wide
sudo k3s kubectl -n gitops-prod get services,pods -o wide
sudo k3s kubectl -n argocd get services
curl --fail --silent --show-error http://10.10.10.10:9090/-/ready
curl --fail --silent --show-error http://10.10.10.10:3100/ready
```

Use actual discovered ClusterIPs/service ports for demo/Argo metrics; native Alloy cannot rely on `.svc` DNS. For DeployLab, verify pod IP, namespace/instance selectors, named `http` port 3000 and separate targets for each replica. Check dropped/headless targets and IPv6 address formatting. Existing `instance` labels may retain DNS identity while scrape `__address__` uses ClusterIP; that is intentional.

Receiver readiness is an HTTP GET check, not proof that remote-write accepts samples. Inspect Alloy remote-write errors/retries and Athena's `up` series; a GET to `/api/v1/write` is not a valid write test. Check latest sample times and both DeployLab pods without generating artificial data. For logs, query fresh time windows in Grafana Explore with the LogQL in [observability](../observability.md#logs), inspect all expected pods/containers, and distinguish stale-entry rejection from current ingestion failure. Host/Docker and Kubernetes sources are distinct.

Before a later config reload, validate the assembled configuration with the service environment available:

```bash
sudo -u alloy /usr/bin/alloy validate /etc/alloy/config.alloy
```

If validation requires `ATHENA_PROMETHEUS_REMOTE_WRITE_URL`, supply that known nonsecret value explicitly through `env`; do not blindly source a root environment file into a shell or expose its contents. Native validation does not prove connectivity. Reload/restart is service-impacting and belongs to the [recovery procedure](../disaster-recovery.md).

## Athena Docker and Prometheus

Use the recorded live directory and exact service/container names:

```bash
cd /home/ops/homelab/docker-compose/telemetry
docker compose ps
docker compose logs --since 1h prometheus
docker inspect --format '{{json .Args}}' prometheus
docker inspect --format '{{range .Mounts}}{{println .Type .Name .Source .Destination}}{{end}}' prometheus
curl --fail --silent --show-error http://10.10.10.10:9090/-/ready
curl --fail --silent --show-error http://10.10.10.10:9090/api/v1/status/flags
curl --fail --silent --show-error http://10.10.10.10:9090/api/v1/targets
curl --fail --silent --show-error http://10.10.10.10:9090/api/v1/rules
curl --get --fail --silent --show-error --data-urlencode 'query=up' http://10.10.10.10:9090/api/v1/query
docker volume inspect telemetry_prometheus_data
sudo nft list table inet prometheus_guard
sudo systemctl status prometheus-guard.service --no-pager
sudo systemctl cat prometheus-guard.service
sudo systemctl cat docker.service
```

Host-local Prometheus access can differ from forwarded traffic; the checks must also be made from Hermes when diagnosing remote-write. For the retained baseline, remote-write is disabled; verify the guarded LAN bind and shared targets rather than expecting the old receiver flag. The project-era receiver checks below preserve historical diagnostics. Confirm the guard bridge/interface matches actual `telemetry_telemetry-net` when later inspecting retained networking. Do not flush Docker/Tailscale rules. Do not use `compose down -v` or create replacement volumes.

Native validators in the already running container (no image pull/new container):

```bash
docker exec prometheus promtool check config /etc/prometheus/prometheus.yml
docker exec prometheus promtool check rules /etc/prometheus/alert.rules.yml
```

The second command validates the known existing infrastructure rules path only. Inspect `rule_files` and mount mapping to identify the additional GitOps rule path; validate every actual rule file with promtool before reload. Exact new live path was not exported. Check evaluation errors and target sample timestamps; acceptance counts of 14 targets/12 rules are not permanent assertions.

For Grafana, verify `grafana` is running, open `http://100.93.224.83:3001`, check Prometheus datasource URL `http://prometheus:9090` and its Save & test result, then query fresh `up` and application series. Verify Loki datasource/log queries separately. Do not replace datasources merely because host access to 9090 is refused. Idle latency gaps are expected; inspect service/environment labels before changing a query.

Athena backups are under `/home/ops/gitops-observability-backup` (`0700`), including historical Compose, iptables/ip6tables and alert configuration; the only exact supplied alert backup basename is `gitops-alerts.before-prod.yml`. List filenames locally and verify timestamps rather than inventing backup names.
