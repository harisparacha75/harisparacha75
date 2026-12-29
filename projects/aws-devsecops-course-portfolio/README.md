# AWS DevSecOps and Cloud Security Portfolio

This project brings together the AWS DevSecOps work I completed while studying the Udemy course **AWS Security: DevSecOps & AWS Security Services & Terraform**.

I wanted one place where someone reviewing my GitHub could understand the workflow, the tools I used, the security decisions behind them and what I still need to validate. I have kept the notes practical and separated my hands-on work from topics covered in the course where I have not yet added implementation evidence.

## What the course covered

- AWS CodeCommit and Git Bash for source control
- AWS CodeBuild and CodePipeline
- IAM roles, inline policies and access control
- SonarCloud quality gates and Snyk scanning
- Terraform for infrastructure as code
- AWS security services and Cloud Security Posture Management (CSPM)
- Amazon EKS and cluster creation with `eksctl`
- Infrastructure and container security scanning with Aqua

## Work I can currently demonstrate

| Area | Work documented | Current status |
|---|---|---|
| CodeCommit | Repository setup and Git authentication troubleshooting | Hands-on work discussed and documented |
| CodeBuild | Configured and ran AWS CodeBuild projects. A captured `AWSProjectBuild-2` build (build #11) completed successfully; all listed phases passed, including `BUILD` and `UPLOAD_ARTIFACTS`. CodeBuild also discovered JUnit and JaCoCo XML reports. | Successful build evidence recorded; see [CodeBuild validation](./docs/codebuild-validation.md) |
| Maven | Java build and test workflow | Commands and project configuration reviewed |
| SonarCloud | Scanner integration and quality analysis | Configuration work documented |
| JaCoCo | XML coverage report path and 0% coverage troubleshooting | Issue recorded; final passing result not yet verified |
| Terraform | Following the course's infrastructure-as-code exercises and troubleshooting local setup | Practical evidence still needs to be added |

I have completed the course. The table above is deliberately narrower than the course syllabus: it identifies the work for which I currently have a clear record in my project notes. I will add screenshots, sanitized configuration and test results as I verify each remaining exercise.

## Pipeline at a glance

The course brings together the following delivery flow:

```text
Developer
   |
   v
AWS CodeCommit
   |
   v
AWS CodePipeline
   |
   v
AWS CodeBuild
   |
   +--> Maven build and tests
   |
   +--> JaCoCo coverage report
   |
   +--> SonarCloud quality analysis
   |
   +--> Snyk security scan
   |
   v
Review results and quality gates
   |
   v
Controlled deployment
```

This is the reference flow represented by the course topics. It is not a claim that every stage is currently connected and passing in a live AWS account.

## Security areas

### Identity and access
- Use IAM roles for AWS services and build jobs.
- Keep permissions limited to the actions and resources a job needs.
- Avoid long-lived access keys in source code or build configuration.
- Review trust relationships as well as permission policies.

### Source code and build pipeline
- Protect repository access and branch changes.
- Keep tokens and passwords out of buildspec files and logs.
- Run code-quality and dependency checks before deployment.
- Treat a quality gate as a release control, not just a dashboard metric.

### Infrastructure as code
- Review Terraform plans before applying changes.
- Scan Terraform configuration for risky defaults and exposed resources.
- Keep state files and credentials out of Git.
- Separate validation from deployment.

### Cloud and container security
The course also covers AWS security services, CSPM, EKS and Aqua scanning. I will add the exact configurations and findings after checking the lab work, rather than publishing sample output as if it came from my AWS account.

## Current issue: SonarCloud coverage

During the Maven and SonarCloud exercise, the project displayed 0% code coverage. I configured the JaCoCo XML report path as:

```text
${project.build.directory}/site/jacoco/jacoco.xml
```

The next checks are to confirm that Maven runs the tests, JaCoCo creates the XML report, the report contains coverage data and SonarCloud reads that exact file. I have not marked this issue as resolved until the result is verified.

## Repository structure

```text
aws-devsecops-course-portfolio/
├── README.md
└── docs/
    ├── pipeline-design.md
    ├── security-controls.md
    └── evidence-checklist.md
```

## References

- [AWS CodePipeline security best practices](https://docs.aws.amazon.com/codepipeline/latest/userguide/security-best-practices.html)
- [AWS CodePipeline identity and access management](https://docs.aws.amazon.com/codepipeline/latest/userguide/security-iam.html)
- [AWS Terraform provider security best practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/terraform-aws-provider-best-practices/security.html)

## About this project

This is a learning and portfolio project based on a completed course and the practical work recorded so far. It is not a production deployment, AWS certification or proof of an external security audit. Any future deployment results will be added with the relevant configuration and evidence.
