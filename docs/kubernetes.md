# Shared Hermes Kubernetes and temporary project validation

Hermes (VM101) provides the shared single-node k3s learning and test environment. The version verified at project acceptance was `v1.36.4+k3s1`; the acceptance observation is not a live check. Hermes is Ubuntu 24.04.5 LTS with four vCPU, 6144 MB RAM, a 32 GB virtual disk and about 5.79 GiB Kubernetes allocatable memory. See [Hermes host](../infrastructure/hermes/README.md), [networking](networking.md), and [operations](operations.md).


The independent Kubernetes GitOps Platform and DeployLab temporarily used this cluster. The six project Applications, three project AppProjects, releases, routes, NodePorts and observer integration below are **historical project validation resources**; Argo CD itself remains operational after teardown, and empty project namespaces were retained. `prod` names a project demonstration environment. **GitOps Platform and DeployLab teardown was verified complete on 2026-12-13**: six project pods, five child Applications plus root, three AppProjects, four NodePorts and project RBAC/credentials/renewal timers/Hermes rules removed. k3s, Argo CD, Traefik, Docker and Tailscale remain operational. See the [separate temporary project inventory and verified teardown results](project-validation.md). The details and immutable release references below preserve historical acceptance; they are not permanent deployment requirements.

## Cluster and datastore

The cluster includes Traefik, CoreDNS, Metrics Server, Local Path Provisioner and the recorded k3s ServiceLB. Historical acceptance also recorded `containerd://2.3.4-k3s1.36`. It uses the default SQLite datastore, not embedded etcd. Observed files were `/var/lib/rancher/k3s/server/db/state.db` (about 19 MB), its WAL (about 11 MB), and SHM (about 32 KB). No etcd snapshot directory was observed. Do not use etcd snapshot commands as the backup procedure for this cluster.

A sound SQLite recovery point requires a consistent copy of the datastore, the k3s server token, relevant server configuration, and careful secret handling. Preserve cluster credentials securely and test restoration on an isolated VM and network. This recovery process has not been tested. Application workloads did not require PVs or PVCs; this does not remove the need to protect cluster state.

## GitOps layout and deployment authority

The platform spans four repositories:

| Repository | Responsibility |
|---|---|
| `SwapnajXD/gitops-platform-app` | GitOps demo application code and CI workflows |
| `SwapnajXD/gitops-platform-config` | Helm charts, environment values, Argo CD Applications/AppProjects, observability, and promotion policy |
| `SwapnajXD/gitops-platform-infra` | Infrastructure/bootstrap repository; currently Ansible Argo CD bootstrap on existing k3s, not VM/k3s provisioning |
| `SwapnajXD/DeployLab` | Shared Flask demo application code and CI workflows |

Application changes enter through pull requests and CI validates the application. CI builds the image, smoke-tests and vulnerability-scans it, and generates an SBOM. The trusted main-branch publication job publishes the validated image to GHCR; PR validation does not publish with privileged credentials. The configuration repository then refers to the image by immutable digest. Configuration changes enter through pull requests, where trusted promotion policy validates the change. An authorized maintainer makes the manual merge decision; Argo CD reconciles Git into the cluster. Argo CD is the deployment authority. Direct `kubectl` workload edits are not the normal deployment path.

For the GitOps demo, promotion PR generation is automated. DeployLab's initial registration and promotion PRs were prepared manually. The config workflow `.github/workflows/promotion-freshness.yml` uses `pull_request_target` and checks out the exact base SHA; PR head is fetched only as data. Base-branch validator code executes and no untrusted PR code runs in the privileged workflow. Required status context is `gitops/promotion-policy`; status writers publish against the exact PR-head SHA. The policy verifies registry digest and enforces application/environment-specific promotion restrictions and explicit rollback metadata.

GitHub main branches are protected: PRs, trusted policy status, and conversation resolution are required; force pushes and branch deletion are disabled. Merge decisions remain manual. Argo CD has read-only Git access, separate from CI write credentials and fine-grained promotion-PR credentials. Solo-maintainer governance, administrator bypass, same-repository trusted writers, and best-effort rather than atomic cross-repository freshness checks remain limitations.

## Argo CD and namespace boundaries

Acceptance inventory: `root`, `gitops-observability`, `gitops-platform-dev`, `gitops-platform-prod`, `deploylab-dev`, and `deploylab-prod`; all six were observed Synced and Healthy. Argo CD v3.6.4 discovers child Applications through the root application.

Namespaces: `argocd`, `gitops-dev`, and `gitops-prod`.

AppProject definitions in the configuration repository currently allow:

| Project | Destinations | Namespace resource allowlist |
|---|---|---|
| `gitops-bootstrap` | `argocd` | `argoproj.io/Application` only |
| `gitops-platform` | `gitops-dev`, `gitops-prod` | `LimitRange`, `ResourceQuota`, `Service`, `ServiceAccount`, `Deployment`, `Ingress`, `NetworkPolicy`, `PodDisruptionBudget` |
| `gitops-observability` | `argocd`, `gitops-dev`, `gitops-prod` | `ServiceAccount`, `Role`, `RoleBinding` |

All three projects allow only source `git@github.com:SwapnajXD/gitops-platform-config.git` and destinations on `https://kubernetes.default.svc`. All three project definitions have an empty cluster-resource allowlist. Core resources use the empty API group; Deployment uses `apps`, Ingress/NetworkPolicy `networking.k8s.io`, PDB `policy`, Role/RoleBinding `rbac.authorization.k8s.io`, and Application `argoproj.io`. The observer service account uses namespace Roles, not cluster-wide grants. All six inspected Application manifests set automated reconciliation with `prune: true` and `selfHeal: true`; root discovers the direct children in `argocd/apps` with `recurse: false`. Review manifests before changing sync policy. The restricted AppProjects constrain application-managed resources; Argo controller installation itself includes cluster-scoped CRDs/RBAC and is not limited to the observer Roles. Repository access for Argo CD is read-only.

## Temporary workload inventory — historical acceptance

| Application | Namespace | Replicas | Service | Ingress | Direct access |
|---|---|---:|---|---|---|
| GitOps demo dev | `gitops-dev` | 1 | `gitops-platform-dev-gitops-platform-app` | `dev.gitops.lab` | `100.91.200.31:30080` |
| GitOps demo prod | `gitops-prod` | 2 | `gitops-platform-prod-gitops-platform-app` | `prod.gitops.lab` | `100.91.200.31:30081` |
| DeployLab dev | `gitops-dev` | 1 | `deploylab-dev` | `dev.deploylab.lab` | `100.91.200.31:30082` |
| DeployLab prod | `gitops-prod` | 2 | `deploylab-prod` | `prod.deploylab.lab` | `100.91.200.31:30083` |

Traefik continues to provide ingress. The above Tailscale URLs are direct NodePort access; they need no `/etc/hosts` entry or SSH tunnel. ClusterIPs are ephemeral service observations, not durable identifiers. Traefik NodePorts observed separately were 32171 and 31989; they are not application NodePorts.

### GitOps demo rollback acceptance

Release A was deployed, Release B promoted to development, development rolled back to A through a configuration PR while production stayed on A, and development restored to B through normal promotion. There is no zero-downtime claim.

| Release | Source commit | Image digest |
|---|---|---|
| A | `d713b7e31d9d24ec4a094eb045a2dabd91977e53` | `sha256:8eeee5590a336b3ff3555aacc3026adb67d7d41e0a284b0eb4c05c2f094aa93c` |
| B | `9a2068e779deb8f02e8acf4695e73e9733647768` | `sha256:ec0cee4aaab8ccfc3addc873a18c29985afa6ce9d06b68480a094f1f4d28d734` |

These are acceptance-time references, not permanent current values.

### DeployLab

DeployLab is a stateless Python Flask/Gunicorn application with no database. It exposes runtime and release metadata, health/readiness endpoints, Prometheus metrics, structured JSON logs, and optional controlled experiments disabled by default. Both environments used the same immutable image at acceptance: source commit `2bd8bca76f92c465fcba8a9d512fd01b5ca8a1a5`, image `ghcr.io/swapnajxd/deploylab@sha256:8f936a5ae77ce956a89aace108f015d1a7a9c6b79eb6e79ecf2409fc006c8060`, build time `2026-12-12T17:20:13Z`.

Container port 3000, service port 80. `/readyz` is startup/readiness, `/healthz` liveness, `/version` release metadata, `/metrics` Prometheus metrics, and `/api/runtime` runtime metadata (confirmed in the available application source). Environment values: `APP_ENV=dev|prod`, `ENABLE_EXPERIMENTS=false`, `LOG_LEVEL=info`, `PORT=3000`, and `IMAGE_DIGEST` from the immutable image reference.

Configured controls: UID/GID/fsGroup 10001, `runAsNonRoot`, RuntimeDefault seccomp, all Linux capabilities dropped, privilege escalation disabled, read-only root filesystem, service account token automount disabled, and 16 MiB memory-backed `/dev/shm` with `TMPDIR=/dev/shm`. Requests are 25m CPU/64Mi memory; limits are 200m/128Mi. Production rolling update uses `maxSurge: 1`, `maxUnavailable: 0`; PDB `minAvailable: 1`. These are chart controls, not penetration-test results or a guarantee of uninterrupted service.

## Resource management and network policy

| Namespace | Maximum pods | CPU requests | Memory requests | CPU limits | Memory limits |
|---|---:|---:|---:|---:|---:|
| `gitops-dev` | 5 | 250m | 256Mi | 1 | 512Mi |
| `gitops-prod` | 5 | 500m | 512Mi | 2 | 1Gi |

Both releases in a namespace share namespace-level ResourceQuota and LimitRange. The inspected chart sets LimitRange default requests 25m/64Mi, default limits 200m/128Mi, and per-container maxima 500m/512Mi in both namespaces. DeployLab disables duplicate policy objects. Production normally runs four pods across both applications; quota allows one additional surge pod. Run production rollouts sequentially to reduce quota contention. NetworkPolicy support exists in the Helm chart but is disabled. Multiple replicas and PDBs do not provide node-level availability on this single-node cluster.

## Independent project acceptance and limitations

Functionally complete within the agreed GitOps and deployment scope: CI/CD, immutable image promotion, protected configuration PRs, Argo CD deployment, dev/prod workloads, controlled rollback, DeployLab, health/readiness and release metadata, application metrics, structured pod logs, remote-write, confirmed dashboard functionality, healthy alert evaluation, four Tailscale NodePorts, and persistent firewall service configuration were verified during acceptance.

Limits: single node; no node-level HA; NetworkPolicy disabled; no tested zero-downtime guarantee; VM restore, off-host backup, backup integrity, firewall cold boot, Alloy cold boot/token behavior, alert firing/notification, and complete security certification are unverified. kube-state-metrics is explicitly deferred. Source-to-image provenance is incomplete; some Loki log classification discrepancies remain; Floci did not reach strict zero-drift convergence; real AWS provisioning is separate and incomplete.

## Configuration repository milestones

Successful changes below are recorded as merged/deployed milestones; PR #12 is a rejected validation exercise. Rejected, closed or unmerged proposals are not deployed changes.

| Configuration PR | Recorded outcome |
|---|---|
| [#6](https://github.com/SwapnajXD/gitops-platform-config/pull/6) | Kubernetes log-label correction |
| [#7](https://github.com/SwapnajXD/gitops-platform-config/pull/7) | Release A development promotion |
| [#8](https://github.com/SwapnajXD/gitops-platform-config/pull/8) | Release A production promotion |
| [#9](https://github.com/SwapnajXD/gitops-platform-config/pull/9) | Trusted promotion policy bootstrap |
| [#11](https://github.com/SwapnajXD/gitops-platform-config/pull/11) | Registry digest verification correction |
| [#12](https://github.com/SwapnajXD/gitops-platform-config/pull/12) | Intentionally invalid digest rejected — validation exercise; not deployed |
| [#13](https://github.com/SwapnajXD/gitops-platform-config/pull/13) | Release B development promotion |
| [#15](https://github.com/SwapnajXD/gitops-platform-config/pull/15) | Controlled development rollback to release A |
| [#16](https://github.com/SwapnajXD/gitops-platform-config/pull/16) | Development restoration to release B |
| [#17](https://github.com/SwapnajXD/gitops-platform-config/pull/17) | DeployLab promotion-policy support |
| [#18](https://github.com/SwapnajXD/gitops-platform-config/pull/18) | Optional runtime digest environment and shared-memory configuration |
| [#19](https://github.com/SwapnajXD/gitops-platform-config/pull/19) | DeployLab development registration |
| [#20](https://github.com/SwapnajXD/gitops-platform-config/pull/20) | DeployLab development Argo CD Application |
| [#21](https://github.com/SwapnajXD/gitops-platform-config/pull/21) | DeployLab development observability |
| [#22](https://github.com/SwapnajXD/gitops-platform-config/pull/22) | Grafana percentage units |
| [#23](https://github.com/SwapnajXD/gitops-platform-config/pull/23) | Idle HTTP error-rate query handling |
| [#24](https://github.com/SwapnajXD/gitops-platform-config/pull/24) | DeployLab production registration |
| [#25](https://github.com/SwapnajXD/gitops-platform-config/pull/25) | DeployLab production Argo CD Application |
| [#26](https://github.com/SwapnajXD/gitops-platform-config/pull/26) | DeployLab production observability |
| [#27](https://github.com/SwapnajXD/gitops-platform-config/pull/27) | Optional Tailscale-protected NodePort access |

## Deferred kube-state-metrics

Do not deploy or rescan as part of routine documentation work. v2.20.0 passed trusted release signature verification but Trivy found 11 fixable HIGH findings (no fixable CRITICAL), failing the project gate. v2.21.0 passed signature verification and had zero fixable HIGH/CRITICAL findings at scan time; a trusted vulnerability assessment attestation verified, but source-to-image provenance was not independently established, SLSA build level unevaluated, and client compatibility with Hermes v1.36.4 unverified. Decision: no deployment, custom image, vulnerability exception, or Kubernetes upgrade solely for this integration. KSM-dependent panels and alerts were deferred; application, Argo CD, host and log observability were functional at acceptance. Project telemetry was later retired during teardown; shared infrastructure observability remains.

## Artemis API access and retained cluster history

Earlier verified workstation setup used `~/.kube/hermes.yaml` with endpoint `https://100.91.200.31:6443`, copied to `~/.kube/config` with mode 0600 and context `hermes`. Adding the Tailscale IP to `tls-san` in `/etc/rancher/k3s/config.yaml` and a historical k3s restart resolved the earlier certificate mismatch; remote node listing succeeded. These are dated operator records, not commands repeated in this task. Keep kubeconfig credentials private. Removal of old EKS contexts did not delete any AWS cluster. Athena's old k3s configuration was backed up before uninstalling; see [rebuild history](history/rebuild-history.md).

A temporary Nginx `lab` namespace exercise previously verified reconciliation, scaling and ingress and was fully removed. That historical cleanup does not describe the now-deployed GitOps/DeployLab workloads. Host `~/k8s/{apps,infrastructure,namespaces}/` directories remain layout records; the GitOps configuration repository is the workload source of truth.

## Service checks

For direct access from Artemis, use `http://100.91.200.31:30080/` through `:30083/` for the four apps. DeployLab also supports `/healthz`, `/readyz`, `/version`, and `/metrics`; the GitOps demo source also confirms `/`, `/healthz`, `/readyz`, `/version`, and `/metrics`. HTTP checks verify reachability at the time run, not availability guarantees.
