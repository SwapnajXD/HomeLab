# Persistent Floci on Hermes

Floci is Docker-based AWS emulation, separate from k3s. The accepted December 20, 2026 closeout retains its existing container, persistent data, read-only image catalog, supervision and monitoring. Earlier stopped/on-demand descriptions describe prior stages. No present service-health check was performed for this documentation.

## Ownership and preservation

`floci-persistent.service` is the accepted sole lifecycle owner; Docker restart policy is **`no`**. The accepted helper adopts the existing container without recreation and verifies its identity, image, mounts, data/catalog, networking/bindings and preservation guards against a private profile. A running container alone is not application readiness.

Installed generic references are `/usr/local/libexec/floci-persistent.py`, `/etc/floci-persistent/profile.json` and `/etc/systemd/system/floci-persistent.service`. The real profile, container/network identifiers, mount sources, catalog/release mappings and access inventory remain private. Checked-in synthetic examples must not be installed over the accepted system.

Docker access remains powerful host authority despite the service sandbox. Preserve the existing container/data and read-only combined catalog. Do not recreate the container, pull a replacement image, edit emulator storage/state or rewrite the catalog as ordinary recovery.

## Dependencies and bounded behavior

The accepted supervisor requires Docker, Tailscale and the existing Floci observability firewall service, with network-online ordering. It verifies actual Docker/Tailscale readiness, expected private bind and guards within a bounded dependency window, then bounded HTTP health/version before systemd READY notification.

Unexpected exit recovery targets only the same verified stopped container. Fixed backoff and bounded retries prevent endless recovery; permanent mismatch/health exhaustion latches for diagnosis. A running but unhealthy container is left running for investigation rather than health-triggered restart. Dependency ordering is configured; a complete host reboot/shutdown or dependency-loss recovery is not established.

## Maintenance and recovery boundary

Use a fresh authorized maintenance window and the canonical supervisor maintenance controls. A bare systemd stop shuts down the container; detach is a distinct guarded operation. Durable maintenance/resume and one-use detach controls are specified in the source documentation. Do not replay an archived lease, repeat an old recovery kit or bypass the supervisor using Compose/Docker restart.

Cold backup requires confirmed stopped-container state and preservation of data, read-only catalog and private recovery profile. Startup can replace stopped ASG guests: verify the intended release, actual application/targets and protected backend/history, rather than requiring obsolete guest IDs. Full environment destroy is not scoped application cleanup.

**Historical acceptance:** one controlled restart recovered the application in **39.729 seconds against a 300-second budget**, preserving the same Floci container and unrelated resources. This is not zero downtime, host reboot acceptance, an outage-duration measurement or full disaster recovery. Earlier catalog maintenance exceeded the budget and remains a limitation.

## Network and monitoring

Retain accepted private/loopback bindings and source restrictions. The historical move away from host port 80 avoided Traefik conflict; old Compose paths, broad port ranges and `latest` image references are dated observations, not a current exposure inventory. Actual binds, helper network and access profiles are private and must be verified before future maintenance.

Athena Prometheus scrapes the dedicated native Hermes observer. Sanitized guest-file logs enter a persistent spool and existing native Alloy forwards them to Loki. Dedicated Grafana dashboard and eleven Grafana rules were accepted; Prometheus remote-write remains disabled. See [observability](../observability.md) and [security](../security.md).

The Floci dev application was restored to Release A at final acceptance and remains a project workload, not a permanent HomeLab application. Final zero-change convergence supersedes earlier four-change drift/Nginx-only recovery descriptions. Real AWS remains deferred.

For implementation and exact future procedures, authorized maintainers should use the [accepted supervisor documentation](https://github.com/SwapnajXD/aws-iac-platform/blob/main/supervision/floci/README.md) and [operational runbook](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/runbook.md), not duplicate their commands here. These references point to the public AWS repository; private operational profiles and receipts remain excluded. [Status](../STATUS.md) records evidence and current unknowns.
