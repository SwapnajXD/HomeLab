# Independent project lifecycle and documentation ownership

HomeLab supplies permanent shared infrastructure. Completed projects can retain persistent integrations and temporary application workloads without making those applications permanent HomeLab services. Latest closeout evidence is December 20, 2026; see [canonical status](STATUS.md).

## Kubernetes GitOps Deployment Platform

Implementation and acceptance completed, including immutable image promotion, dev/prod reconciliation, metrics/logs and controlled Git rollback. Temporary project workloads were retired on **December 13**: six pods, root/five child Applications, three AppProjects, four application NodePorts, dedicated observer credentials/renewal, project access rules and eleven GitOps Prometheus alerts were removed. Remote-write was disabled.

Shared k3s, Argo CD, Traefik, Docker, Tailscale and central monitoring remained. Empty project namespaces and the historical Grafana dashboard were retained for future demonstrations. The dashboard does not imply fresh telemetry. Subsequent end-to-end redeployment and clean-room installation remain unverified. Public showcase finalized at `79a10f8`; [public project overview](https://github.com/SwapnajXD/gitops-deploy-platform).

Detailed release identities, namespace controls, Helm/Argo manifests, promotion policy, acceptance and future restoration belong in the canonical project documentation below. Do not reapply old project dependencies merely to satisfy historical checks.

## AWS Infrastructure & CI/CD Platform

Floci implementation and acceptance completed; repository finalized at `27387d6`. Final transitions/rollback, zero-change convergence, guarded recovery, controlled restart and scoped cleanup/redeployment were accepted. **Release A was restored**, with persistent runtime/data/catalog, supervisor and monitoring retained. Exactly the application ASG was deleted/recreated; this was not a full environment teardown.

Floci is persistent project runtime on Hermes, not a Kubernetes workload. The dev application and emulated infrastructure/backend remain project-owned. Their retention does not make them permanent HomeLab applications. Real AWS deployment and its runtime gates remain deferred. The [AWS platform repository](https://github.com/SwapnajXD/aws-iac-platform) is public; private profiles, receipts and operational inventory remain excluded.

## Maintainer source index

These links point to the public showcase, configuration and AWS platform repositories. HomeLab owns host responsibilities, shared inventory and operational boundaries; projects own their implementation and detailed procedures.

| Source | Canonical documentation |
|---|---|
| GitOps lifecycle | [Final status](https://github.com/SwapnajXD/gitops-deploy-platform), [acceptance](https://github.com/SwapnajXD/gitops-platform-config/blob/main/docs/acceptance.md), [teardown/redeployment](https://github.com/SwapnajXD/gitops-platform-config/blob/main/docs/teardown-redeployment.md) |
| GitOps monitoring | [Observability](https://github.com/SwapnajXD/gitops-platform-config/blob/main/observability/README.md) |
| AWS lifecycle | [Status](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/STATUS.md), [acceptance](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/floci-acceptance.md), [portfolio completion](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/portfolio-completion.md) |
| Floci supervision and operations | [Accepted supervisor](https://github.com/SwapnajXD/aws-iac-platform/blob/main/supervision/floci/README.md), [operational runbook](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/runbook.md) |
| Floci monitoring | [Observability and limitations](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/floci-observability.md) |
| AWS publication boundary | [Publication review](https://github.com/SwapnajXD/aws-iac-platform/blob/main/docs/publication-review.md) |

Private Tailscale/mobile acceptance and site-specific recovery kits stay in the restricted evidence store; they are not public links or installation instructions.

## Historical topology and evidence

The [project validation diagram](../diagrams/project-validation.mmd) remains the historical acceptance topology, not a current service map. Its former workloads, NodePorts and remote-write path are retired. It is preserved unchanged with earlier operational identifiers and needs separate publication review before reuse. Current diagrams use logical names.

Original completion reports, incident records, source history and archives remain unchanged. Earlier acceptance measurements do not establish present health. The Floci access transaction's stopped-container observation preceded later recovery/adoption; it is not the final lifecycle disposition.
