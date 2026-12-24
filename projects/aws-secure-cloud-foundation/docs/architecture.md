# Architecture

## Scope

This lab provisions one Amazon S3 bucket and applies a small set of preventive controls. It is intentionally narrow so the configuration can be reviewed without a large account setup.

## Components

1. Terraform declares the bucket and its security settings.
2. Amazon S3 stores objects after an operator explicitly deploys the configuration.
3. GitHub Actions runs formatting, initialization, validation and Checkov scanning on relevant pushes and pull requests.
4. Checkov evaluates the Terraform configuration against infrastructure-as-code security policies.

## Security controls

| Control | Implementation | Purpose |
|---|---|---|
| Public access blocked | S3 Block Public Access | Reduces accidental public exposure |
| ACLs disabled | BucketOwnerEnforced ownership | Removes ACL-based access paths |
| Encryption at rest | SSE-S3 | Encrypts objects at rest using S3-managed keys |
| Versioning | S3 versioning enabled | Helps recover from some accidental overwrites or deletions |
| TLS required | Bucket policy denies non-TLS requests | Protects data in transit to the bucket |

## Delivery flow

A contributor opens a pull request. GitHub Actions checks formatting and validity, then scans the Terraform directory with Checkov. A reviewer examines the code and findings. Deployment remains a separate, manual action by an account operator.

## Trust boundaries

- GitHub repository and workflow execution
- The operator's workstation and AWS credential provider
- The AWS account and S3 service

The validation workflow does not need AWS credentials. Deployment credentials must never be stored in source code or repository files.
