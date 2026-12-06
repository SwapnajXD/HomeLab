# Interview-ready project claims

Use claims supported by repository evidence and identify operator-reported validation as such. Do not imply production use, high availability or tested disaster recovery.

## Supported claims

- Designed and operated a Proxmox-based homelab separating virtualization/networking, observability and Kubernetes experimentation across Apollo, Athena and Hermes.
- Built a Prometheus/Grafana/Loki telemetry stack and integrated host and Docker metrics/logs from a single-node K3s VM.
- Diagnosed Athena telemetry failures from disk exhaustion, identified an unextended LVM allocation, expanded the guest filesystem online, and verified service/target recovery.
- Investigated repeated unclean shutdown evidence using NVMe/SATA SMART data and boot/journal history, documenting uncertainty instead of asserting a root cause.
- Maintained sanitized configuration snapshots, incident records, backup evidence and explicit operational limitations in Git.
- Practiced Kubernetes reconciliation, service discovery, scaling and ingress in a temporary exercise; the exercise was cleaned up and no persistent application workload is currently claimed.

## State claims precisely

- Post-repair VM 101/102 backups are local to Apollo and passed `zstd -t`; this verifies compression integrity, not restore or boot success.
- The lab is one physical host and a single-node K3s cluster. There is no HA claim.
- Hermes host and Docker telemetry has been observed in Athena. Kubernetes/containerd pod logs and Kubernetes-level metrics are not established.
- Athena disk exhaustion was repaired. Apollo power reliability remains unresolved, and the SATA backup disk has concerning SMART attributes.
- Terraform examples and Floci work are historical local AWS-compatible experiments. The active homelab is not Terraform-provisioned; real cloud deployment is not claimed.
- No current Telegram integration, tested alert delivery, off-host backup or restore drill is established.

## Not currently supported

Do not claim production workloads/users, HA, automated infrastructure provisioning, tested disaster recovery, complete Kubernetes observability, current notification delivery or independent power-failure protection. See the [roadmap](roadmap.md) for next evidence-building work.
