# AWS Secure Cloud Foundation

A small AWS security lab built with Terraform. The first iteration focuses on a common storage risk: an S3 bucket that is accidentally exposed or stores data without expected safeguards.

This is a learning project, not a production-ready landing zone. It creates no AWS resources until you deliberately run `terraform apply`.

## Controls in this lab

- S3 Block Public Access
- Bucket-owner-enforced object ownership (ACLs disabled)
- Default server-side encryption using S3-managed keys (SSE-S3)
- Bucket versioning
- Bucket policy denying requests sent without TLS
- GitHub Actions checks for Terraform formatting, validation and Checkov findings

## Layout

```text
aws-secure-cloud-foundation/
├── README.md
├── docs/
│   ├── architecture.md
│   └── threat-model.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
└── .github/workflows/terraform-security.yml
```

## Validate without deploying

From the terraform directory:

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

GitHub Actions also scans the configuration with Checkov. These checks do not require AWS credentials and do not create cloud resources.

## Optional deployment

Do not deploy this lab just to make the portfolio look active. An S3 bucket can incur charges, and AWS pricing and account settings can change. Review current pricing and your AWS budget alerts first.

If you choose to deploy, copy `terraform.tfvars.example` to `terraform.tfvars`, set a globally unique bucket name, configure credentials locally using an approved method, run `terraform plan`, review the plan and apply only if you accept the costs. Never commit credentials or real account identifiers. Run `terraform destroy` when finished and verify the resources are gone.

Versioning can retain object versions, so deletion may fail if you upload objects. This example is intended to be tested with an empty bucket.

## Limitations

- SSE-S3 keeps the first lab simple. A real environment may require SSE-KMS, key policies and key-rotation decisions.
- The TLS-only policy does not replace identity permissions, organization-level controls or monitoring.
- This is one storage-control example, not a complete AWS security baseline.
- No AWS deployment or live security test is claimed.

## Status

Initial lab configuration documented. The workflow is designed to validate the configuration in GitHub Actions; deployment remains an optional manual step.
