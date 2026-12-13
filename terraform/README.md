# Terraform and AWS automation

Active AWS Infrastructure Automation Platform source is maintained in the sibling `aws-iac-platform` repository, with separate real AWS and Floci backend/provider configuration. Floci runs on Hermes through Docker Compose; functional emulator acceptance is recorded with four residual proposed changes. Real AWS runtime provisioning/acceptance remains incomplete. The HomeLab itself and k3s are not claimed to be Terraform-provisioned.

See [Floci integration and limitations](../docs/services/floci.md), [status](../docs/STATUS.md), and [infrastructure inventory](../docs/infrastructure.md). Earlier [Floci](../archive/v1/terraform/floci/) and [LocalStack](../archive/v1/terraform/localstack/) examples remain historical archives, not current provisioning roots. Keep state, plans and credentials outside Git.
