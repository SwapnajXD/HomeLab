# Independent AWS platform references

The AWS Infrastructure & CI/CD Platform completed its agreed Floci implementation/acceptance, finalized at `27387d6`. Persistent supervised Floci runtime and monitoring were retained; scoped application ASG cleanup/redeployment restored Release A. The project was not fully torn down, and its application is not a permanent HomeLab service.

Real AWS deployment remains deferred. HomeLab/k3s are not claimed to be Terraform-provisioned. Source, backend ownership, detailed acceptance and future operational procedures remain in the [public AWS repository](https://github.com/SwapnajXD/aws-iac-platform); private evidence remains excluded. Use the [maintainer source index](../docs/project-validation.md#maintainer-source-index), [Floci guide](../docs/services/floci.md) and [status](../docs/STATUS.md).

Archived [Floci](../archive/v1/terraform/floci/) and [LocalStack](../archive/v1/terraform/localstack/) examples are historical, not current provisioning roots. Keep state, plans, identities and credentials outside public documentation. No Terraform operation is part of documentation synchronization.
