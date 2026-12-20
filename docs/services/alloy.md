# Native Hermes Alloy and retained integrations

Hermes uses native `alloy.service`, distinct from Athena's Docker Alloy. Recorded references are `/usr/bin/alloy`, `/etc/alloy/config.alloy`, `/etc/default/alloy` and persistent state `/var/lib/alloy/data`; historical version is 1.19.2. No installed version or current permissions were rechecked here.

## Shared collection and project history

Native Docker logging is shared HomeLab infrastructure. Kubernetes observer/scrape/log/renewal additions belonged to the GitOps project and were retired December 13, when the original Docker logging baseline was restored. Do not expect its observer kubeconfig, RBAC, token-renewal timer, environment settings or restart drop-ins to remain active.

Subsequent AWS project acceptance added Floci sanitized file components without replacing shared Docker collection or creating another Alloy service. Preserve the full merged configuration and existing writer/positions. December 6 source snapshots and pre-GitOps backups omit later additions; none is an automatic current recovery baseline.

## Floci log integration

The dedicated native observer is a separate service using the existing trusted Alloy identity. It reads only approved owned guest application files through a fixed bounded non-root reader. Fields/events are allowlisted before persistent sanitized batches/cursors are written. Existing Alloy reads the spool and forwards to Athena Loki. Preserve persistent positions, collector state, recognized batches and any private event-inbox ACLs.

Docker socket access remains host-root-equivalent; a systemd sandbox does not make that authority unprivileged. Event receiver credentials/accounts are separate and must not gain Docker access. Genuine controller-event delivery acceptance, complete startup/terminal logs, rotation and sustained spool/resource soak remain deferred.

## Startup and recovery

A Tailscale listener-address readiness improvement was recorded during the earlier project. Its surviving effective drop-in/timeout and post-retirement permissions are unverified; ordering after Tailscale alone does not prove address readiness. The Floci observer has its own persistent source guard, distinct from retired Kubernetes token renewal. Confirm actual unit dependencies before any future maintenance.

Use the complete current config and required service environment for native validation before a separately authorized reload. Preserve active configuration and state first; do not restore an old Docker-only file over accepted Floci components or revive retired observer credentials. No reload/restart or validation against hosts occurred here.

See [observability](../observability.md), [configuration inventory](../configuration-exports.md) and [troubleshooting](../runbooks/observability-troubleshooting.md). Exact collector/log/event implementation belongs in the [AWS observability guide](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/floci-observability.md), a public source reference. GitOps renewal details belong in its canonical [source index](../project-validation.md#maintainer-source-index), not this retained-service guide.
