# Security controls and design notes

These notes capture the security principles relevant to the AWS DevSecOps course. They are a design checklist, not a claim that every control has been deployed.

## Identity and access management

| Control | What to check |
|---|---|
| Dedicated service roles | CodeBuild and CodePipeline should use roles for their own tasks |
| Least privilege | Restrict actions and resources instead of granting broad administrator access |
| Trust policy | Confirm only the intended AWS service or principal can assume a role |
| Secret handling | Keep passwords, tokens and access keys out of Git and build logs |
| Policy review | Check inline and managed policies for unnecessary permissions |

## Secure CI/CD

| Control | What to check |
|---|---|
| Source integrity | Restrict who can push to protected branches |
| Build isolation | Keep build permissions separate from deployment permissions where possible |
| Dependency security | Run Snyk or an equivalent dependency scan and review findings |
| Code quality | Configure SonarCloud quality gates and understand what causes a failure |
| Test coverage | Confirm JaCoCo report generation before interpreting SonarCloud coverage |
| Deployment approval | Require an appropriate review before production changes |

## Infrastructure as code

- Review Terraform plans before applying.
- Scan Terraform files for public exposure, weak encryption and overly broad permissions.
- Keep Terraform state and secrets out of public repositories.
- Use remote state controls and locking when a shared environment is introduced.
- Avoid running Terraform with broad, long-lived credentials.

## AWS security and CSPM

The course includes AWS security services and Cloud Security Posture Management. When documenting these labs, record the service enabled, the account or resource scope, the finding or control evaluated, the remediation and the validation result. Do not publish account IDs, resource names that reveal private infrastructure, or unredacted screenshots.

## Kubernetes and EKS

For an EKS exercise, document:
- How the cluster was created and which version and Region were used.
- How access to the Kubernetes API was restricted.
- How IAM permissions and Kubernetes RBAC were separated.
- How worker nodes and container images were assessed.
- Which Aqua scan was run and how findings were handled.

Do not publish kubeconfig files, tokens, cluster credentials or private endpoint details.

## Evidence standard

A control should only be marked implemented when there is a configuration or console record and a validation result. A course lecture, a diagram or a sample policy is useful learning material, but it is not proof of a live implementation.
