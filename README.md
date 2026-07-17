# AWS CI/CD Project

A fully automated CI/CD pipeline built on AWS native services, orchestrated end-to-end by **AWS CodePipeline**. Code pushed from a local IDE flows through source control, review, build, artifact storage, deployment, and finally lands on a managed application platform backed by a relational database.

## Architecture

![AWS CI/CD Project Architecture](images/architecture-diagram.png)

```
User (IntelliJ) → Git Repository → AWS CodeCommit → AWS CodeBuild (Review)
   → AWS CodeBuild (Build) → S3 Artifact Storage → AWS Deploy
   → AWS Elastic Beanstalk → Amazon RDS
```

All stages are coordinated by a single **AWS CodePipeline**, which triggers and sequences each step automatically whenever new code is committed.

## Pipeline Stages

| Stage | AWS Service | Description |
|---|---|---|
| **Source** | AWS CodeCommit | Developer writes code in IntelliJ and pushes it to a Git repository hosted on CodeCommit, triggering the pipeline. |
| **Review** | AWS CodeBuild | Runs code quality/review checks (lint, static analysis, tests) before the code proceeds. |
| **Build** | AWS CodeBuild | Compiles/packages the application and produces deployable build artifacts. |
| **Artifact Storage** | Amazon S3 | Build artifacts are stored in an S3 bucket, acting as the handoff point between Build and Deploy stages. |
| **Deploy** | AWS Deploy | Pulls the artifact from S3 and prepares it for release to the target environment. |
| **Hosting** | AWS Elastic Beanstalk | Hosts and runs the deployed application, handling provisioning, load balancing, and scaling. |
| **Database** | Amazon RDS | Elastic Beanstalk application instance connects to a managed RDS database instance for persistent data storage. |

## Workflow

1. A developer writes code locally in **IntelliJ IDEA** and commits/pushes it to a **Git repository**.
2. The push lands in **AWS CodeCommit**, which serves as the pipeline's source stage and trigger.
3. **AWS CodePipeline** picks up the change and moves it into the **Review** stage, where **CodeBuild** validates the code.
4. On success, the pipeline proceeds to the **Build** stage, where **CodeBuild** compiles the application and outputs artifacts to an **S3 artifact storage bucket**.
5. The **Deploy** stage retrieves the artifact from S3 and hands it off for release.
6. The application is deployed to **AWS Elastic Beanstalk**, which manages the runtime environment.
7. The Beanstalk-hosted application connects to an **Amazon RDS** instance for its database layer.

## Tools & Services Used

- **IDE:** IntelliJ IDEA
- **Version Control:** Git
- **Orchestration:** AWS CodePipeline
- **Source Control:** AWS CodeCommit
- **Build/Test:** AWS CodeBuild
- **Artifact Storage:** Amazon S3
- **Deployment:** AWS Deploy
- **Application Hosting:** AWS Elastic Beanstalk
- **Database:** Amazon RDS

## Notes

- The pipeline is fully managed and serverless — no build servers to provision or maintain.
- CodeBuild is used twice in this pipeline: once for review/validation and once for the actual build step.
- S3 acts as the durable handoff layer between Build and Deploy, decoupling the two stages.
- Elastic Beanstalk abstracts away infrastructure management (EC2, load balancer, auto scaling) for the hosted application.
