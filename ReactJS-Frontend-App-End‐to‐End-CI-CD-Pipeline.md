




## Overview


SDLC process & CI/CD pipeline for the ReactJS frontend App project to automates build, test, artifact publish (SNAPSHOT/RELEASE), maven based release mechanism, and environment-specific deployments. Currently artifacts are non-containerized zip file which contains all the optimized html, css, js files. Only artifacts produced from a release are allowed to deploy to prod, for other cases artifacts like both SNAPSHOT or RELEASE versioned are allowed to deploy on nonprod env. Non-prod (dev, QA, stage) environments are hosted on a single EC2 instance (different directories & ports). Prod runs on an isolated EC2 in a separate VPC.


## Tech stack
1. Code: JavaScript, ReactJS library, Vanilla CSS, BootStrap framework, 
1. Build tool: Maven, npm
1. CI/CD Pipeline: GitLab CI/CD
1. Artifactory: JFrog
1. Version Control system: Git & GitLab
1. Build output: build/ (static files) packaged into zip file by maven assembly
1. Web server: Nginx (Nginx container not used; static files served from host Nginx)
1. Deployment hosts: nonprod EC2 (multiple envs on same host), prod EC2 isolated even in a separate VPC.
1. Backend API Routing: Uses Nginx reverse proxy for hitting the backend api endpoint
1. Artifact transfer: SCP from CI runner; deployment via shell scripts, reload & restart nginx




## SDLC Workflow
**Please note:** main branch is the protected branch, means no one can direct push except admin, MR is required to push change on main which also enforces code review. 
1. Change Request Raised(Feature/Bug fixes).
1. Create a (feature or bugfix) Branch from stable main branch.
1. Developer can start working on that new branch, this branch cannot have the release jobs otherwise all jobs are present.
1. Developer can commit their changes and it gets auto-deploy to DEV and QA env for runtime testing.
1. Once the changes finalized & also approved by the DEV & QA Lead that development & testing is complete, afterwards DEV raise a MR from it's source branch to the main branch.
1. As soon as we raise the MR, a MR pipeline trigger which only compiles.
1. Code review should be happens on MR and multiple people should review the code.
    1. When the MR reject, then dev will look into it again and fix it.
    2. or When the MR approve, the change will be auto-merge to the main branch.
1. Pipeline on main branch auto-trigger as soon as the changes merge, now this main branch pipeline will contains everything. These jobs will be auto-trigger sequentially: Lint, Build, test, snapshot publish, release, if any jobs failed then pipeline will not proceed further, but if it's all succeeded at the end a released git Tag has been generated, and immediately a pipeline starts on that released git Tag which will publish the final zip artifacts to artofactory and also DEV & QA deploy auto-trigger, afterwards you can trigger the STAGE env deploy button & at the end, prod env deploy button.

That's how the changes has been pushed to the production env with almost negligible risk of unstable/corrupted/bug prone artifact to be deploy on prod, because if any issues found it'll be caught in earlier stages like compilation, unittest, nonprod env etc.




## CI/CD workflow (high level)

1. MR → pipeline runs: compile (only in Merge request event)
1. Build → package ZIP (mvn install -DskipTests)
1. Unit & Integration tests execution (mvn clean test)
1. Artifact publish → publish snapshot zip to jfrog artifactory
1. Deployment to nonprod → Download CI snapshot zip into runner, SCPs artifact from runner to nonprod EC2 and triggers deploy script which will replace zip content on target dir & reload nginx service. [visit here for check the sample run](https://gitlab.com/my-first-group5031428/blog-frontend/-/pipelines/2079544542)
![Screenshot_2025-10-08_at_00.12.27](uploads/8e792e910f84bafcdf011a3a5cd5ce40/Screenshot_2025-10-08_at_00.12.27.png)
1. Release tag (only run on main branch) → Release job trigger on main branch pipeline, create the release tag & pipeline triggered by tag perform final prod deployment (only allowed on CI_COMMIT_TAG). Prod deploy job also require manual trigger. [visit here for check the sample run on main](https://gitlab.com/my-first-group5031428/blog-frontend/-/pipelines/2079552871) and [visit here for check the sample run on git Tag](https://gitlab.com/my-first-group5031428/blog-frontend/-/pipelines/2079558156)
![Screenshot_2025-10-08_at_00.09.15](uploads/43322d368a734f6c069268b19d28a574/Screenshot_2025-10-08_at_00.09.15.png)

![Screenshot_2025-10-08_at_00.10.40](uploads/0e8f6426c4e92739a248aa2b749db7a0/Screenshot_2025-10-08_at_00.10.40.png)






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



