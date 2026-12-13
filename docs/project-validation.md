# Temporary project validation environments

HomeLab is permanent infrastructure for learning, experimentation and testing. The Kubernetes GitOps & Deployment Platform, DeployLab and AWS Infrastructure Automation Platform are independent projects that temporarily used its resources. Project acceptance does not establish a permanent HomeLab service or a requirement to keep that project deployed.

**Kubernetes project teardown is pending.** No removal has been executed or verified by this documentation correction. Historical acceptance describes the last recorded deployment; it does not establish current runtime health. Names such as `gitops-prod` and `deploylab-prod` identify project demonstration environments, not HomeLab production services.

## Lifecycle and ownership

| Category | Retained HomeLab infrastructure | Temporary project resources / evidence |
|---|---|---|
| Compute and administration | Apollo, Hermes VM101, Athena VM102, Artemis, bridge/Tailscale, VM backups | Project namespaces and workloads consume shared capacity; acceptance does not reserve that capacity permanently |
| Kubernetes | Hermes k3s, SQLite datastore and existing components including Traefik, CoreDNS, Metrics Server and Local Path Provisioner | Project Argo CD installation/bootstrap and six Applications, AppProjects, demo/DeployLab releases, namespace quota/LimitRange/PDBs, ingress routes and four direct NodePorts |
| Observability | Athena Prometheus/Grafana/Loki, existing exporters and Docker log pipelines, native Hermes Alloy | Application/Argo discovery and scrape jobs, pod-log collection, observer service account/RBAC/kubeconfig/renewal, project alerts and dashboards |
| Host configuration installed during validation | Shared host services and networking continue to require safe configuration management | NodePort guard/k3s dependency, Alloy project fragments/env/renewal and Athena remote-write/guard/Docker dependency must be reviewed as installed project-related changes; removing a diagram node does not remove a live dependency |
| AWS emulation | Shared on-demand Floci Docker runtime and API on Hermes | AWS project's emulated VPC/IAM/compute/ASG/ALB, buckets/state/locks and release/bootstrap experiments; no permanent HomeLab ALB/application service |
| Independent repositories | HomeLab records resource boundaries and operational lessons | Project code, CI, desired state, release evidence and cleanup ownership remain with their project repositories |

The permanent [architecture](architecture.md) and [service/port inventory](networking.md) exclude project workloads. The configuration inventory retains installed project attachments explicitly so pending cleanup cannot leave undocumented dependencies. No retention or teardown decision for the AWS emulator's project state is inferred from the Kubernetes teardown status.

## Project validation topology — historical acceptance

This separate diagram preserves the project-era topology formerly shown as permanent HomeLab architecture. Its dev/prod workloads, Argo reconciliation, NodePorts, pod telemetry and emulated ALB are temporary project resources. It is not the desired permanent service topology or proof that teardown happened.

```mermaid
flowchart LR
  Artemis["Artemis<br/>Arch Linux / fish<br/>admin workstation"]
  GitHub["GitHub<br/>app + config + infra repositories"]
  Apollo["Apollo<br/>Proxmox VE"]
  Backups[("Storage disk<br/>local VM backups")]
  subgraph Hermes["Hermes VM 101 · 10.10.10.11 · 100.91.200.31"]
    K3s["Single-node k3s"]
    Argo["Argo CD"]
    Traefik["Traefik ingress"]
    Dev["gitops-dev<br/>GitOps app + DeployLab"]
    Prod["gitops-prod<br/>GitOps app + DeployLab"]
    Guard["nftables NodePort guard<br/>tailscale0 allow / other local ingress drop"]
    AlloyH["Native Alloy<br/>metrics + pod logs"]
    Floci["Docker Floci<br/>API 4566 · ALB 8081"]
    K3s --> Argo
    K3s --> Traefik
    K3s --> Dev
    K3s --> Prod
    Guard -->|application traffic| Dev
    Guard -->|application traffic| Prod
  end
  subgraph Athena["Athena VM 102 · 10.10.10.10 · 100.93.224.83"]
    PGuard["Prometheus nftables guard"]
    Prom["Prometheus"]
    Graf["Grafana :3001"]
    Loki["Loki"]
    Prom --> Graf
    Loki --> Graf
    PGuard -.->|filters| Prom
  end
  Apollo --> Hermes
  Apollo --> Athena
  Apollo -->|backup management| Backups
  Hermes -.->|VM backup| Backups
  Athena -.->|VM backup| Backups
  Artemis -->|"Administrative traffic: Tailscale / SSH / API"| Hermes
  Artemis -->|"Tailscale browser access"| Graf
  GitHub -->|"GitOps reconciliation: read-only repo access"| Argo
  AlloyH -->|"Metrics: LAN remote-write :9090"| Prom
  AlloyH -->|"Logs: Loki push :3100"| Loki
  Traefik --> Dev
  Traefik --> Prod
  Artemis -->|"Application traffic: Tailscale 30080–30083"| Guard
  Artemis -->|"Emulator traffic: API 4566 / ALB 8081"| Floci
```

## Recorded project access inventory

These endpoints are historical acceptance references for the temporary Kubernetes validation environment, not permanent HomeLab services or guaranteed URLs. Retain protection for any still-present exposure until separately reviewed cleanup is confirmed.

| Host | TCP port | Temporary purpose | Recorded access path |
|---|---|---|---|
| Hermes | 30080 | GitOps Dev | Tailscale-protected NodePort |
| Hermes | 30081 | GitOps Prod | Tailscale-protected NodePort |
| Hermes | 30082 | DeployLab Dev | Tailscale-protected NodePort |
| Hermes | 30083 | DeployLab Prod | Tailscale-protected NodePort |

### Application access at acceptance

| Application | Namespace | Observed ClusterIP | Service port | Tailscale URL |
|---|---|---|---:|---|
| GitOps Dev | gitops-dev | 10.43.126.63 | 80 | http://100.91.200.31:30080 |
| GitOps Prod | gitops-prod | 10.43.247.62 | 80 | http://100.91.200.31:30081 |
| DeployLab Dev | gitops-dev | 10.43.225.169 | 80 | http://100.91.200.31:30082 |
| DeployLab Prod | gitops-prod | 10.43.162.139 | 80 | http://100.91.200.31:30083 |

ClusterIPs are deployment-time observations and may change on service recreation. At acceptance these direct URLs required neither hosts-file edits nor SSH tunnels. Recorded temporary Traefik ingress names were `dev.gitops.lab`, `prod.gitops.lab`, `dev.deploylab.lab`, `prod.deploylab.lab`; clients can supply a Host header for checks without local DNS changes.

Configuration PR #27 introduced optional NodePort services: feature commit `de3f598`, merged main `5018b5e`, four trusted checks passed, no administrator bypass. Chart default is ClusterIP. Schema permits only ClusterIP/NodePort, requires nodePort for NodePort (30000–32767), and prohibits it for ClusterIP. No image rebuild/change or direct kubectl service mutation was used. A hard Argo refresh was needed after merge before actual services changed. See [operations](operations.md).

## Historical acceptance and operational lessons

- [Kubernetes project record](kubernetes.md) preserves repository ownership, CI/promotion policy, immutable release references, namespace controls, restricted Argo/observer permissions, accepted dev/prod deployment and the Git-controlled rollback exercise.
- [Observability record](observability.md) preserves service ClusterIP versus host DNS troubleshooting, per-pod scraping, structured logs, accepted rules/dashboard imports and evidence limitations. Those signals extend shared telemetry for a project; they are not permanent service requirements.
- [Alloy](services/alloy.md), [security](security.md) and [configuration inventory](configuration-exports.md) preserve token renewal, startup and guard behavior, known file paths and unverified hardening/boot behavior. These dependencies must be understood before any future cleanup.
- [Floci](services/floci.md) preserves the host-port conflict lesson, emulator-only bootstrap corrections, functional recovery and four residual proposed changes. This is not real AWS deployment acceptance.
- [Acceptance evidence register](STATUS.md) retains observed revisions, counts and limits. Project completion remains historical even after later removal; source repositories/evidence should not be deleted to erase a deployment.

## Kubernetes teardown — pending, not executed

This is a documentation checklist for a later separately scoped change, not an executable teardown runbook or authorization to change infrastructure.

1. Identify current project-owned resources and other consumers before removal. Preserve release/policy/acceptance evidence and restricted recovery material without exporting credentials.
2. Review root/child Argo reconciliation, automated pruning and Application finalizers. Prepare a deliberate project-source retirement sequence so removed resources are not recreated and unrelated namespaces/workloads are not deleted.
3. Plan removal of the temporary demo/DeployLab releases, ingress routes, NodePorts and project namespace policies only after ownership review. Review project Argo components separately from the shared k3s installation; do not infer that k3s or Traefik must be removed.
4. Retire project telemetry selectors, observer credentials/RBAC and renewal jobs, project alert rules and dashboard panels in a coordinated order that preserves host/Docker telemetry and unrelated Grafana content.
5. Review installed NodePort guard/k3s dependency, Alloy drop-ins/env and Athena receiver/guard/Docker dependency. Reconcile service dependencies before removing a guard or credential; decide explicitly whether any shared host improvement should remain. Do not blindly restore old global rulesets or configuration files.
6. After a separately authorized teardown, record what was actually removed/retained and verify shared k3s/Floci availability as applicable, telemetry, host networking and unrelated services. Update the lifecycle status only from evidence. **No step above has been performed or verified here.**
