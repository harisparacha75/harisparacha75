# AWS CodeBuild validation

## Result

A captured AWS CodeBuild run for the project `AWSProjectBuild-2` completed with **Succeeded** status.

- Build number: **11**
- Region shown in the console: **Asia Pacific (Sydney), ap-southeast-2**
- Build phase duration shown: **95 seconds**
- Report discovery: JUnit XML and JaCoCo XML reports
- Final phase: **COMPLETED — Succeeded**

The phase view showed the following phases as successful:

| Phase | Result |
|---|---|
| SUBMITTED | Succeeded |
| QUEUED | Succeeded |
| PROVISIONING | Succeeded |
| DOWNLOAD_SOURCE | Succeeded |
| INSTALL | Succeeded |
| PRE_BUILD | Succeeded |
| BUILD | Succeeded |
| POST_BUILD | Succeeded |
| UPLOAD_ARTIFACTS | Succeeded |
| FINALIZING | Succeeded |
| COMPLETED | Succeeded |

## What this demonstrates

This run provides evidence that the CodeBuild project could retrieve its source, provision a build environment, execute its build phase and complete artifact upload. The discovered JUnit and JaCoCo reports show that test and coverage report formats were made available to CodeBuild.

A successful CodeBuild run does not, by itself, prove that every security check passed or that the full CodePipeline deployment workflow is production-ready. Those claims need their own scan results and deployment evidence.

## Evidence and security notes

The console evidence was reviewed on 29 December 2026. The AWS account number, role identifier and full build ARN are intentionally not reproduced here.

Before publishing screenshots, redact account IDs, ARNs, private repository details, tokens, credentials and any sensitive build-log values.
