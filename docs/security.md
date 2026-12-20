# Security boundaries and restricted access

Latest access evidence closed **December 20, 2026**. This page records accepted design and historical results, not present enforcement, penetration-tested security or a new hardening phase. Exact policy, device identities, addresses, source sets, rule hashes and rendered configurations stay private.

## Tailscale policy and host guards

Retained approval and activation evidence records the full applied Tailscale policy matching the approved candidate in all parsed sections. Existing native policy-test evidence and scoped reviews were reused; no policy test or access probe was rerun here. Required management paths and Athena's observer access were accepted in their recorded scope. A rejected/closed listener alone cannot prove a policy denied traffic.

Persistent controls have separate ownership:

| Control | Accepted responsibility / boundary |
|---|---|
| Tailscale policy | Approved source/destination authorization, including Floci restrictions; overlay membership is not blanket access |
| Hermes Floci observer guard | Source-restrict the native metrics endpoint to Athena |
| Athena monitoring guard | Restrict Loki to approved producers and Grafana/Alloy to approved operators; protect INPUT and Docker-forwarded paths and retain IPv6 treatment |
| Athena Prometheus guard | Retained independent restriction for existing Prometheus access; remote-write remains disabled |
| Supervisor preservation guards | Verify expected private bindings/network/catalog/container before lifecycle actions; not a substitute for network authorization |

Host guard files/services persist independently of project applications. Verify actual enabled loaders, dedicated tables, source sets and Docker bridge identities before later recovery; table existence is insufficient. Do not flush rulesets or blindly enable the default global nftables manager. Docker/Tailscale/Kubernetes rules and unrelated producers/operators must be preserved.

## Accepted restricted Android Grafana access

The earlier Android Grafana NO-GO was resolved and superseded by final private acceptance on December 20. A narrow Athena firewall exception was applied and persisted; the operator confirmed normal Android Grafana loading, increased exception counters, persistence and preservation of prior restrictions. The execution receipt records GO and matching approved transaction source. Remote root backup details were retained on Athena and were not fetched again for this reconciliation.

The exception is for the approved Android device over Tailscale **IPv4 to Grafana only**. It covers the host Grafana publication and a Docker-forwarded path constrained by original publication and translated container port. It does not add the device to broader operator/log source sets, grant Loki or Alloy access, permit arbitrary container destinations, or add LAN/UDP/IPv6 exceptions. Grafana authentication remains an application boundary; no new application role or anonymous access is inferred.

The existing enabled firewall loader reads the accepted persistent file. This proves configured persistence and the accepted file/loader checks, not a successful reboot. Pre-existing IPv6 Grafana unavailability remains documented. Future revocation/recovery must reconcile both the exact private exception and policy ownership through a separately reviewed change; do not replay the correction or remove the entire monitoring guard.

## Evidence sequence and privacy

Private approval/activation summaries, final acceptance JSON and the Android exception execution receipt were located and reviewed. Prepared-only reports and earlier authentication/Android failures are superseded history. At the access transaction Floci was deliberately stopped; subsequent AWS lifecycle acceptance records recovery, supervision and maintenance release. Do not combine observations from those stages into a contradictory current status.

No private evidence, tailnet identifiers, actual device IPs, allowlists, credentials, profiles, hashes identifying private inventory or raw diagnostics were copied here. Current public guides use logical names. Historical diagrams/snapshots/incidents and Git history retain older operational details and require separate publication disposition; this documentation update does not rewrite them.

## Retired integration and remaining limits

The GitOps application NodePorts, dedicated Hermes guard and observer identity/renewal were retired December 13. Their historical unit bodies are not a retained-host recovery baseline. A future GitOps redeployment must use its canonical runbook with current ownership review.

Docker socket access held by Floci/native Alloy/observer remains host-root-equivalent despite process restrictions. Keep private recovery material and credentials out of Git. Apollo reliability and the historical Proxmox-exporter credential issue remain in preserved incident records; current credential status was not inspected. One physical host, single-node Kubernetes, deferred GitOps NetworkPolicy enforcement and unverified full recovery remain limits. See [status](STATUS.md), [firewall recovery](runbooks/firewall-recovery.md) and [configuration inventory](configuration-exports.md).
