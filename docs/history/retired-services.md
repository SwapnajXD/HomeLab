# Historical and retired services

The V2 platform preserves engineering history without advertising retired experiments as active services.

| Material | Status | Engineering outcome |
|---|---|---|
| Hestia CT 101 | Retired in the September 12 rebuild | September backup verified before destruction; ID 101 reused for Hermes VM |
| Athena VM 100 | Deleted after migration validation | Telemetry/data moved to VM 102 / Ubuntu 24.04; six VM100 archives were still present on Apollo Storage in the Dec 6 inventory |
| Athena K3s | Removed | Configuration backed up; fresh K3s runs on Hermes |
| Portainer and Floci on Athena | Removed | Portainer data archived; Floci moved to Hermes and its retained runtime now has accepted systemd supervision |
| Olympus Dashboard API | Retired from active deployment | Backend maintenance no longer justified the value; source retained in `archive/v1/docker-compose/dashboard-api/` |
| Custom Homepage data widgets | Retired | Replaced with stock Homepage features and a lightweight visual theme; Homepage was subsequently retired with Hestia |
| Old data-fetch scripts and associated cron/data-sync pipeline | Historical / retired from deployment | Retained `archive/v1/scripts/fetch_*.sh` work demonstrates integration and operational lessons |
| LocalStack | Deprecated | Superseded by Floci, now on Hermes; historical Terraform examples retained |
| [Pre-V2 roadmap](../../archive/v1/documentation/roadmap-pre-v2.md) | Historical / superseded | Original milestones, abandoned plans and priorities preserved verbatim |

The lifecycle is **Build → Test → Operate → Evaluate → Retire / Replace**. Keeping source records what was learned; it does not mean the service is still running.

The detailed [postmortems](postmortems.md) and [rebuild history](rebuild-history.md) preserve implementation decisions. The duplicated legacy changelog has been moved to [`archive/documentation`](../../archive/documentation/README.md); use the concise [project timeline](project-timeline.md) for current chronology. Incident records retain their historical wording and should not be treated as live status.

Other old experiments retain their existing status unless evidence supports reclassification. The archive's old relative links and time-relative wording belong to its original root-document context; use the links above to navigate current documentation.

The proposed [Olympus infrastructure dashboard](../olympus.md) is distinct from the retired V1 aggregation API. Its intended Hermes K3s deployment is not yet reported complete.

## Completed project retirement index

The Kubernetes GitOps Deployment Platform completed acceptance and retired its temporary workloads on December 13, 2026; shared k3s/Argo CD/Traefik and monitoring, empty namespaces and historical dashboard were retained. See [canonical lifecycle](../STATUS.md) and [project ownership](../project-validation.md). Subsequent end-to-end redeployment remains unverified. The AWS Floci project is not fully retired: persistent runtime/monitoring and Release A application were retained at December 20 closeout.
