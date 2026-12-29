# Evidence checklist

Use this list to turn course exercises into evidence a technical reviewer can follow.

| Exercise | Evidence to add | Safety check |
|---|---|---|
| CodeCommit and Git Bash | Repository view, sanitized clone/push workflow and relevant Git commands | Hide account identifiers and credentials |
| CodeBuild | Build project configuration and a successful build log | Redact environment variables and log secrets |
| CodePipeline | Pipeline stage view and run result | Hide account IDs and private repository details |
| IAM roles and policies | Sanitized trust relationship and least-privilege policy | Remove account IDs and sensitive ARNs |
| SonarCloud quality gate | Analysis summary and Quality Gate result | Do not expose organization tokens |
| JaCoCo coverage | Report file and SonarCloud coverage result | Use a non-sensitive demo project |
| Snyk | Scan summary and remediation note | Remove project tokens and private package details |
| Terraform | Sanitized configuration, plan and validation output | Never commit state files or credentials |
| AWS security services / CSPM | Enabled service, evaluated control and finding/remediation evidence | Redact account and resource identifiers |
| EKS with eksctl | Cluster creation steps and access-control configuration | Never publish kubeconfig or cluster credentials |
| Aqua scanning | Image or infrastructure scan summary and remediation | Remove private image registry credentials |

## Before publishing

- Remove AWS account IDs, access keys, secret values, tokens and private endpoints.
- Check logs for environment variables and command output that may contain secrets.
- Do not upload Terraform state files, kubeconfig files or credential stores.
- Explain whether the result came from a real lab, a local test or a course example.
- Include the date and the exact tool or service version where it matters.
- Describe unresolved findings honestly.
