




## Overview

This document outlines the SDLC process & CI/CD pipeline structure for the ReactJS frontend App project which use to automates build, test, artifact publish (SNAPSHOT/RELEASE), maven based release mechanism, and environment-specific deployments. The Application is containerized, so that the final produced artifacts is a Docker container image. Any new changes required for a release like html, css, js or nginx config files, all will be include in a docker image during the build & generated image to be published on Container Registry (AWS ECR). Only artifacts produced from a release tag are allowed to deploy to prod, and otherwise artifacts like both SNAPSHOT or RELEASE versioned are allowed to deploy on nonprod env. All Deployment env is on Kubernetes Cluster. Non-prod (dev, QA, stage) environments are hosted on a single AWS EKS Cluster(separated by different K8's deployments & service workload in same cluster). Prod runs on an isolated EKS cluster in a separate VPC.

## Tech stack
1. Code: JavaScript, ReactJS library, Vanilla CSS, BootStrap framework, 
1. Build tool: Maven, npm
1. CI/CD Pipeline: GitHub Actions
1. Artifactory: JFrog
1. Container Registry: AWS ECR
1. Version Control system: Git & GitHub
1. Build output: 
   1. First build/ dir (static files) packaged into zip file by maven assembly, and inlcude into the docker image.
   2. Nginx webservices is being used inside the container and also customized nginx configuration also done in docker image.
   4. Backend API Routing: Uses Nginx reverse proxy for hitting the backend api endpoint.
   3. Final docker image published on ECR.
1. Deployment:
   1. Application: Shared Kubernetes AWS EKS cluster (nonprod), Dedicated separate AWS EKS cluster in separate VPC (prod)
   2. Database: Standalone shared RDS (nonprod), Dedicated separate RDS in separate VPC (prod)
1. Deployment process: 
   1. Update the Manifest files of K8 deployment which got the updated image tag, 
   2. Connect to the Jumpserver of AWS EKS Cluster (CI runner → EC2), 
   3. Apply the changes via kubetctl apply, then kubernetes will does the rest to release the new image without any downtime.
4. Process manager: Manages the process ID for the springboot application
5. Logging: (WIP) Enable log4j in application & implement ELK Stack
6. Monitoring: (In Future) Enable Infra monitoring


## SDLC Workflow
**Please note:** main branch is the protected branch, means no one can direct push except admin, PR is required to push change on main which also enforces code review. This is a basic flow for a release development:
1. Change Request Raised (Feature/Bug fixes).
1. Create a (feature or bugfix) Branch from source git ref or stable main branch.
1. Developer can start working on that new branch, this branch cannot have the release and prod deploy jobs otherwise all jobs are present.
1. Developer can commit their changes and it gets build, test, publish & auto-deploy to DEV and QA env for runtime testing.
1. Once the changes finalized & also approved by the DEV & QA Lead that the development & testing is complete, Afterwards DEV raise a PR from it's source branch to the main branch.
1. As soon as we raise the PR, a PR pipeline trigger which only compiles.
1. Code review should be happens on PR and multiple people should review the code.
    1. When the PR reject, then dev will look into it again and fix it.
    2. or When the PR approve, the changes will be auto-merge to the main branch.
1. Pipeline on main branch auto-trigger as soon as the changes merge, now this main branch pipeline will contains everything. These jobs will be auto-trigger sequentially: Build, test, snapshot publish, release, DEV & QA deploy, if any jobs failed then pipeline will not proceed further, but if it's all succeeded, then STAGE env deploy auto trigger and followed by the prod deploy job. 

That's how the changes has been pushed to the production env with almost negligible risk of unstable/corrupted/bug prone artifacts to be deploy on prod, because if any issues found it'll be caught in earlier stages like compilation, unittest, nonprod env, code review etc.





## CI/CD workflow (high level)
1. When dev is working on feature branch and feature branch build pipeline can able to build, test, publish everything but deploy access only on DEV and QA environment from feature branch. For deploy changes on STAGE and PROD, Dev needs to raise PR to main branch.
1. PR → pipeline runs: compile (only in Pull request event)
1. Once changes pushed on main branch, then again the full build pipeline runs:
   1. Maven Build 
     → Package Zip (mvn install -DskipTests)
     → Unit & Integration tests execution (mvn clean test)
     → Publish the produced maven artifacts such as zip into Jfrog Artifactory.
   1. Docker Build 
     → build the docker image and include the produced build content into it
     → publish the docker image on Container Registry (ECR)
   1. Deployment of nonprod jobs (DEV and QA environment jobs). 
[visit here for check the sample run](https://github.com/devopswithprashant/dwp-platform-ui/actions/runs/19788441054)


1. Release tag (only run on main branch) → Release job trigger on main branch pipeline, create the release tag.
[visit here for check the sample run](https://github.com/devopswithprashant/dwp-platform-ui/actions/runs/19788501254)

1. Release publish: this workflow publishes release artifacts into artifactory & AWS ECR from the latest release tag created; Deployment of nonprod and prod jobs, DEV → QA → STAGE → PROD. [visit here for check the sample run](https://github.com/devopswithprashant/dwp-platform-ui/actions/runs/19788509845)






## AWS Infrastructure Architecture
### Production High level overview
![Screenshot_2025-09-19_at_00.43.32](uploads/22d6928a951e53139aee378144b038fe/Screenshot_2025-09-19_at_00.43.32.png)

### Production Low level overview
![Screenshot_2025-10-07_at_21.52.53](uploads/bbab5185e98db1658014dbc7c6bacee2/Screenshot_2025-10-07_at_21.52.53.png)

### Non-Production High level overview
![Screenshot_2025-09-19_at_00.49.00](uploads/f829fbb3846f90f4107b2722a3f529ac/Screenshot_2025-09-19_at_00.49.00.png)

### Non-Production Low level overview
![Screenshot_2025-10-07_at_21.50.00](uploads/b0137d2123f81d44cf86c30ec30127de/Screenshot_2025-10-07_at_21.50.00.png)



## Key concepts

1. Release/protected branch gating: Only pipeline runs triggered by a main (protected) branch can able to create released git Tag, and only git tag pipeline may deploy to prod. Non-prod deployments run can achievable from non-protected branches or from git tag too.
1. Nonprod layout (single EC2): multiple envs on same host, separated by directories (e.g. /opt/apps/ui/dev   /opt/apps/ui/qa, /opt/apps/ui/stage). Nginx reverse proxy does the rest to serve the target env directory. If we visit dev.devopswithprashant.com then dev directory files will be served, If we visit qa.devopswithprashant.com then qa directory files will be served and similarly for stage env
1. Prod layout: Isolated EC2 in separate VPC; only release artifact deployed to prod /opt/apps/backend/prod nd served by Nginx on standard ports.



### Rollback strategy
1. Keep previous zip releases in releases/backup. Rollback: replace current with desired backup release and reload Nginx.

### Security & networking
1. Nonprod – host exposed only to internal network, accessible by CI runner & dev team.
1. Prod – hosted in separate VPC with restricted ingress (only necessary ports) and hardened security groups and post 80 (http) & 443 (https) is allowed for everyone.

### Improvements roadmap (DevOps)
1. Move static site into Docker image with Nginx for consistent CI artifacts → ECR + ECS to enable blue/green deployments.
1. Use signed artifacts in an artifact repo; enable immutable releases.
1. Automate cache invalidation and CDN in front of Nginx if global delivery required.



## More Readings & useful links

- [Visit here](https://gitlab.com/my-first-group5031428/blog-frontend) for project codebase repository
- [Visit here](https://gitlab.com/my-first-group5031428/blog-frontend/-/blob/main/README.md) for application documentation
- [Visit here](https://gitlab.com/my-first-group5031428/blog-frontend/-/pipelines) for project pipeline dashboard



