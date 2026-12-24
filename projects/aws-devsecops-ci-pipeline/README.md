# AWS DevSecOps CI/CD Pipeline — Learning Project

## Overview

This page records hands-on work with an AWS-based build and code-quality workflow while following a tutorial. The exercise has involved AWS CodeCommit, AWS CodeBuild, a Maven-based Java project, SonarCloud analysis and Quality Gate checks. JaCoCo coverage reporting was also configured and troubleshot. Amazon S3 was part of the wider AWS build exercise; its exact role still needs to be documented from the actual build configuration.

This project is in progress. It does not claim a production deployment or a fully passing pipeline.

## Components explored

| Component | Purpose in the exercise | Current evidence/status |
|---|---|---|
| AWS CodeCommit | Source repository | Repository setup and Git authentication troubleshooting |
| AWS CodeBuild | Runs the build | Build project and build configuration explored |
| Maven | Builds and tests the Java application | Maven commands and project configuration reviewed |
| SonarCloud | Static analysis and code-quality reporting | Analysis and scanner configuration worked on |
| SonarCloud Quality Gate | Evaluates configured quality conditions | Setup explored; passing status not confirmed |
| JaCoCo | Generates Java test coverage data | XML report path configured; 0% coverage issue remained under troubleshooting |
| Amazon S3 | Storage used in the wider AWS exercise | Exact artifact flow and bucket configuration not documented yet |

## Workflow being developed

```text
Developer
   |
   v
AWS CodeCommit
   |
   v
AWS CodeBuild
   |
   +--> Maven build and tests
   |
   +--> JaCoCo coverage report
   |
   +--> SonarCloud analysis
             |
             v
       Quality Gate review
```

This is the intended workflow being explored, not a claim that every stage is passing or fully automated.

## Work undertaken

- Set up and troubleshot Git authentication for the CodeCommit repository.
- Worked through the CodeBuild project and build configuration.
- Used Maven commands to build and test a Java application.
- Configured SonarCloud analysis.
- Investigated why SonarCloud displayed 0% code coverage.
- Configured the JaCoCo XML report path as ` ${project.build.directory}/site/jacoco/jacoco.xml `.

## Current issue: SonarCloud coverage

The coverage integration has not yet been confirmed as resolved. A 0% result can occur when tests are not executed, JaCoCo does not generate the XML report, the configured path does not match the generated file, or analysis runs before the report is available.

The next validation is to:

1. Run the Maven test phase.
2. Confirm that `target/site/jacoco/jacoco.xml` is generated.
3. Confirm the XML contains coverage data for application classes.
4. Confirm the SonarCloud scanner receives the correct report path.
5. Re-run analysis and inspect coverage and Quality Gate results.

No successful coverage result or passing Quality Gate is claimed here yet.

## Security considerations

- Never commit AWS access keys, personal access tokens, SonarCloud tokens or unredacted build logs.
- Use IAM roles and least-privilege permissions for AWS build access.
- Store CI/CD secrets in an appropriate secret-management service.
- Review buildspec changes because build jobs execute commands with the permissions of their build role.

## Project status

**In progress.** This page records the tools and troubleshooting work undertaken so far. It is not evidence of a production deployment or a fully passing DevSecOps pipeline.
