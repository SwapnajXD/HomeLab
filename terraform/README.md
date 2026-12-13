# Terraform and AWS automation

The independent AWS Infrastructure Automation Platform temporarily validates against shared HomeLab Floci resources. Its emulated stacks/application/state are project resources rather than permanent HomeLab services; the Floci runtime is an on-demand lab tool. GitOps/DeployLab teardown was verified complete on 2026-12-13; Floci remains installed but stopped, and AWS project lifecycle/state cleanup is separate. See [project lifecycle](../docs/project-validation.md).

AWS Infrastructure Automation Platform source is maintained in the sibling `aws-iac-platform` repository, with separate real AWS and Floci backend/provider configuration. Floci runs on Hermes through Docker Compose; functional emulator acceptance is recorded with four residual proposed changes. Real AWS runtime provisioning/acceptance remains incomplete. The HomeLab itself and k3s are not claimed to be Terraform-provisioned.

See [Floci integration and limitations](../docs/services/floci.md), [status](../docs/STATUS.md), and [infrastructure inventory](../docs/infrastructure.md). Earlier [Floci](../archive/v1/terraform/floci/) and [LocalStack](../archive/v1/terraform/localstack/) examples remain historical archives, not current provisioning roots. Keep state, plans and credentials outside Git.
