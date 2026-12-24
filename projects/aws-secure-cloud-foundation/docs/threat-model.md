# Threat model

## Purpose

This is a lightweight threat-model note for the S3 configuration in this lab. It is not a formal assessment of an organization's AWS environment.

## Assets

- Objects stored in the S3 bucket
- Object versions and metadata
- AWS account permissions used to manage the bucket
- Terraform configuration and the GitHub repository

## Threats and mitigations

| Threat | Potential impact | Mitigation in this lab | Remaining work |
|---|---|---|---|
| Bucket becomes publicly accessible | Data disclosure | Block Public Access and disable ACLs | Review account-level controls and bucket policy changes |
| Data sent over an unencrypted connection | Interception risk | Deny non-TLS bucket requests | Confirm clients use current TLS configurations |
| Stored objects are not encrypted | Data exposure | SSE-S3 default encryption | Assess whether SSE-KMS is required |
| Accidental overwrite or deletion | Data loss | Versioning enabled | Define retention, recovery and deletion procedures |
| Unsafe Terraform change is merged | Security control weakened | GitHub Actions validation and Checkov scan | Require human review and branch protection |
| Deployment credentials leak | Unauthorized AWS actions | No credentials in repository or workflow | Use short-lived credentials and least-privilege IAM for future deployment automation |

## Assumptions

- The bucket is dedicated to this lab.
- The operator has authority to create and manage the resource.
- The repository is public, so secrets, customer data and account identifiers do not belong here.
- Automated scanning supports review; it does not prove that a design is secure.

## Out of scope

Organization-wide SCPs, centralized CloudTrail, GuardDuty, Security Hub, network architecture, data classification, backup strategy and incident response operations.
