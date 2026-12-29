# Pipeline design

## Purpose

The aim of this exercise is to understand where security checks fit into an AWS CI/CD workflow, rather than treating security as a final step after development.

## Reference workflow

```mermaid
flowchart TD
    A[Developer] --> B[AWS CodeCommit]
    B --> C[AWS CodePipeline]
    C --> D[AWS CodeBuild]
    D --> E[Maven build and tests]
    E --> F[JaCoCo coverage report]
    F --> G[SonarCloud analysis]
    G --> H[Snyk security scan]
    H --> I{Checks reviewed}
    I -->|Pass| J[Controlled deployment]
    I -->|Findings| K[Fix and run again]
    K --> D
```

This diagram describes the course workflow and the integration being studied. It should not be read as evidence that every service is already wired together in the user's AWS account.

## Component responsibilities

| Component | Responsibility |
|---|---|
| CodeCommit | Stores application source code |
| CodePipeline | Coordinates source, build, test and deployment stages |
| CodeBuild | Runs build commands in a managed build environment |
| Maven | Compiles the Java project and runs tests |
| JaCoCo | Produces Java code coverage data |
| SonarCloud | Reports code quality and configured quality gate results |
| Snyk | Scans supported dependencies and code for security issues |

## Pipeline security considerations

- Give CodeBuild a dedicated service role rather than embedding AWS credentials in build commands.
- Limit the service role to the resources and actions required by the build.
- Store third-party tokens in a secrets manager and avoid printing them in logs.
- Pin or review build tools and dependencies.
- Make test, coverage and security scan results visible to reviewers.
- Require an explicit review before deployment to sensitive environments.

## SonarCloud coverage troubleshooting

The configured report path was:

```text
${project.build.directory}/site/jacoco/jacoco.xml
```

A useful troubleshooting sequence is:

1. Run Maven tests and confirm they execute.
2. Check whether the JaCoCo XML report is generated.
3. Open the report and confirm it contains package and class coverage.
4. Confirm the SonarCloud scanner runs after report generation.
5. Confirm the scanner points to the actual report path.
6. Review the new analysis and Quality Gate result.

A configured report path alone does not prove that coverage is being collected.
