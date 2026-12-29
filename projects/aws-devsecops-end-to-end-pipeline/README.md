# AWS End-to-End DevSecOps Pipeline

A hands-on learning project built while completing the Udemy course **AWS Security: DevSecOps & AWS Security Services & Terraform**.

This repository documents the parts of the workflow for which I have practical evidence: an AWS CodeBuild run, SonarCloud analysis, Maven test and coverage report discovery, Snyk plugin execution, and an OWASP ZAP HTML report with an S3 report-storage location.

This is a lab portfolio, not a production deployment or a claim that every course topic has been implemented.

## What I built and checked

### 1. Source and build workflow

- Used AWS CodeCommit as the source repository.
- Configured an AWS CodeBuild project named `aws-devsecops-endToEnd-pipeline`.
- Ran a Maven-based Java build.
- The recorded CodeBuild run (build number 3) completed with **Succeeded** status.
- CodeBuild discovered JUnit XML and JaCoCo XML reports.

### 2. Code quality and test coverage

The captured SonarCloud project overview showed:

| Metric | Captured result |
|---|---:|
| Quality gate | Passed |
| Code coverage | 29.2% |
| Code duplication | 0.0% |
| Issues | 1 |

These are the values visible in the captured analysis at the time. They are not a claim that the project has no outstanding issues. Coverage is a baseline and can be improved by adding meaningful tests.

### 3. Dependency security

The CodeBuild log shows the Maven Snyk plugin being invoked. The captured log excerpt does not show the final Snyk findings, so this portfolio does not claim a clean dependency scan or a particular vulnerability count.

### 4. Dynamic application security testing

I generated an OWASP ZAP HTML report using ZAP 2.16.0. The report identifies `https://www.example.com` as its target and records:

| Alert severity | Count |
|---|---:|
| High | 0 |
| Medium | 2 |
| Low | 2 |
| Informational | 3 |

The report includes observations such as missing or incomplete HTTP security headers. Since the target is the example.com demonstration site, these results must not be interpreted as findings from an application I own or a production system.

An S3 bucket created for this lab was intended for report storage, and the console screenshot shows a `zap-reports/` prefix. The account-specific bucket name is intentionally omitted from this public documentation. The screenshot confirms the bucket location and prefix, but does not establish that the HTML report object itself was uploaded successfully.

## Workflow at a glance

```text
AWS CodeCommit
      |
      v
AWS CodeBuild
      |
      +--> Maven build and tests
      |
      +--> JaCoCo / JUnit report discovery
      |
      +--> Snyk Maven plugin invocation
      |
      +--> SonarCloud code analysis
      |
      +--> OWASP ZAP HTML report (separate demonstrated scan)
                         |
                         v
                 Amazon S3 report location
```

The diagram describes the tools and evidence collected during the lab. It should not be read as proof that every stage is wired into one fully automated pipeline.

## Tools used

- AWS CodeCommit
- AWS CodeBuild
- Amazon S3
- Apache Maven
- SonarCloud
- JaCoCo
- JUnit
- Snyk Maven plugin
- OWASP ZAP

## What I learned

- How to run a Maven build through AWS CodeBuild using CodeCommit as the source.
- How to expose JUnit and JaCoCo reports to CodeBuild.
- How to interpret a SonarCloud quality gate separately from coverage and issue counts.
- How dependency scanning fits into a Maven build.
- How to generate and review an OWASP ZAP HTML report.
- Why scan scope and evidence matter when reporting security findings.

## Current limitations and next steps

- Increase test coverage beyond the captured 29.2% baseline.
- Review and resolve the single issue shown in SonarCloud.
- Capture the complete Snyk scan output before reporting dependency findings.
- Confirm the ZAP HTML report object is uploaded to S3 and document its exact object key.
- Run ZAP only against an application I own or have explicit permission to test.
- Add sanitized configuration and screenshots with account identifiers, credentials, tokens and other sensitive data removed.

## Evidence notes

The results above are transcribed from screenshots captured during the lab on 24 December 2026. Screenshots should be added to this repository only after checking them for account IDs, role names, URLs, credentials and other identifying or sensitive information.
