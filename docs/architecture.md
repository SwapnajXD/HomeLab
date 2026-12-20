# Permanent HomeLab architecture

Apollo provides Proxmox virtualization, storage, private networking and local backups for Hermes and Athena in one physical failure domain. Artemis is the administrative workstation, not an additional server. Recorded allocations are unchanged; see [inventory](infrastructure.md).

Hermes retains shared k3s, Argo CD, Traefik, Docker, Tailscale and native Alloy. The December 20 project closeout records persistent Floci, its supervisor and native observer. Athena retains centralized Prometheus, Grafana, Loki, Alloy and supporting services. This is a retained design, not a fresh health report.

```mermaid
flowchart TB
    Artemis["Artemis: administration"] --> Management["Approved Tailscale access"]
    Android["Approved Android client"] --> Management
    subgraph Apollo["Apollo: Proxmox / one physical failure domain"]
      Network["Private networking / routing"]
      Backup[("Separate local backup disk / not off-host")]
      subgraph Hermes["Hermes VM101"]
        Cluster["Shared single-node k3s / SQLite"]
        Argo["Retained Argo CD / Traefik"]
        Runtime["Docker / Tailscale"]
        Supervisor["Persistent Floci supervisor"]
        Floci["Existing Floci / persistent data / read-only catalog"]
        Observer["Native Floci observer / native Alloy"]
        Project["Retained Floci dev application: project-owned"]
        Cluster --> Argo
        Runtime --> Supervisor --> Floci
        Floci --> Project
        Floci --> Observer
      end
      subgraph Athena["Athena VM102"]
        Prom["Shared Prometheus / remote-write disabled"]
        Loki["Shared Loki / Alloy / exporters"]
        Grafana["Grafana / shared and project monitoring"]
        Prom --> Grafana
        Loki --> Grafana
      end
      Network --- Hermes
      Network --- Athena
      Hermes -.->|VM backup| Backup
      Athena -.->|VM backup| Backup
    end
    Management -->|approved administration| Hermes
    Management -->|restricted Grafana access| Grafana
    Observer -->|private scrape endpoint| Prom
    Observer -->|sanitized logs| Loki
    Note["Dated retained design: not a current health check"] -.-> Floci
```

## Infrastructure and project ownership

Shared cluster/monitoring services are permanent infrastructure. Floci supervision, observer, spool, monitoring and guards are persistent project-specific integrations. The Floci dev application was restored to Release A at final acceptance; it is retained project workload, not a permanent HomeLab application. Real AWS remains deferred.

Kubernetes GitOps/DeployLab workloads and their access/observer integrations were retired December 13. Shared Argo CD/Traefik, empty project namespaces and the historical dashboard remain; subsequent end-to-end redeployment is unverified. Detailed desired state and acceptance belong in the [project source index](project-validation.md#maintainer-source-index).

Approved Android Grafana access uses the accepted Tailscale policy plus a narrow persistent Athena IPv4 exception. It does not grant mobile access to Loki/Alloy. See [security](security.md), [networking](networking.md) and [canonical evidence status](STATUS.md). No node-level HA, off-host protection or tested full-host restoration is claimed.
