# Floci AWS emulation on Hermes

Floci is a Docker-based AWS emulator, separate from k3s. Compose location `/home/ops/apps/floci/compose.yml`; persistent bind `/home/ops/apps/floci/data:/app/data`. A Docker socket mount is present in the recorded configuration. Access to that socket grants substantial Docker daemon/host control; a read-only socket bind does not make Docker API operations read-only. Exact socket mapping options and the full live Compose file remain unexported.

Floci is a shared on-demand experimentation tool, installed but stopped in the operator's 2026-12-13 verified state. The independent AWS Infrastructure Automation Platform's emulated VPC/IAM/compute/ASG/ALB, state and acceptance results below remain historical project records. GitOps/DeployLab teardown is complete and does not establish AWS emulator resource/state cleanup. Recorded API/HTTP ports are configuration history, not current live endpoint claims. See [verified temporary environment lifecycle](../project-validation.md).

## Port conflict and access

Floci previously published `80:80`, conflicting with k3s Traefik. The Compose file was backed up (backup filename unrecorded) and changed to `8081:80`. API `4566` stayed unchanged: `http://hermes:4566`. Additional reported published ranges are 6379–6399, 7001–7099 and 9200–9299. The older Hermes snapshot lists only the first two ranges; exact current mappings and purposes require live inspection and must not be guessed.

After the port migration, GitOps ingress returned HTTP 200 and Floci API continued working. Initial emulated ALB access on 8081 returned 503; later AWS-project emulator recovery recorded HTTP 200 and healthy replacement capacity. These are successive stages, not contradictory current-state claims.

Optional Artemis fish helper, emulator dummy credentials only:

```fish
function floci
    env -u AWS_PROFILE -u AWS_SESSION_TOKEN \
        AWS_ACCESS_KEY_ID=test \
        AWS_SECRET_ACCESS_KEY=test \
        AWS_DEFAULT_REGION=ap-south-1 \
        AWS_EC2_METADATA_DISABLED=true \
        aws --endpoint-url http://hermes:4566 $argv
end
```

Never use real AWS credentials for Floci. Region is `ap-south-1`. Recorded buckets: `swapnajxd-aws-iac-platform-tfstate`, `aws-iac-platform-dev-alb-logs-000000000000`. Bucket visibility proves neither state recoverability nor real AWS acceptance.

## AWS Infrastructure Automation Platform integration

Sibling `aws-iac-platform` develops Terraform locally against Floci. It includes VPC, security groups, IAM, compute, Auto Scaling and ALB emulation; it does not establish full AWS parity. Real AWS and Floci backend examples are separate. Floci uses compatible DynamoDB locking; S3-native locking is configured/planned for the real deployment and not runtime accepted. Keep real AWS implementation and emulator-specific work separate; do not migrate backend state during troubleshooting.

Recorded limitations/fixes:

- ASG `EnableMetricsCollection` returned `UnsupportedOperation`; unsupported Floci ASG metrics configuration was omitted.
- Flow-log role/tag readback, launch-template security-group readback and unsupported tag-list APIs produced emulator discrepancies.
- Initial instance bootstrap exited 141 and ALB returned 503. Floci bootstrap was corrected to configure/start Nginx directly with explicit health checks and improved errors. The real AWS path remained separate and unchanged by those fixes.
- Replacement instance became healthy; emulated ALB returned 200. This uses Floci's direct Nginx path and does not prove DeployLab deployment through AWS Docker/SSM/ECR.
- Final convergence still proposed four emulator-related changes. Functional acceptance was achieved with limitations; strict zero drift was not achieved. Do not hide readback discrepancy through undocumented state edits or claim real AWS provisioning/acceptance.

Source evidence: `aws-iac-platform/docs/STATUS.md`, `docs/compute-alb.md`, backend examples, and `modules/compute/user_data.sh.tftpl`. Later real AWS release/Ansible/cloud observability configuration exists but runtime gates remain open. See [status](../STATUS.md) and [recovery](../disaster-recovery.md).
