# GitHub Actions Job Concurrency Demo

Workflow file: `.github/workflows/concurrency.yml`

Push this folder to a GitHub repository on the `main` branch, then open the Actions tab. You can also run the workflow manually using `workflow_dispatch`.

The build job uses a branch-specific concurrency group and cancels earlier running builds in that group. The test job runs after build succeeds.

The build and test commands are demonstration placeholders.
