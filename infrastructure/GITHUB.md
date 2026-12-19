# GitHub releases

During setup, inspect the target repository's default branch, existing release branches and connected deployments. Create missing release branches from the same initial release commit for a new repository. Preserve existing release history when adopting a project. Check deployment triggers before publishing a branch.

## Staging and production

| Long-lived branch | Railway environment | Verification |
| --- | --- | --- |
| `staging` | `staging` | Deploy the change, then exercise the affected journeys with test data. |
| `production` | `production` | Promote verified staging changes and check the live result. |

For hosted services, use the existing Railway `production` environment and create `staging` alongside it. Match each service's [trigger branch](https://docs.railway.com/deployments/github-autodeploys) to its [environment](https://docs.railway.com/environments). An offline native app uses the branch workflow without Railway resources.

## Check and promote

1. Run the [test plan](../testing/AGENTS.md) on pull requests and pushes to the default and release branches. Use unique names for required checks. Configure [branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) where available.
2. For GitHub-connected services using Actions, enable Railway's **Wait for CI** when supported. Confirm the [workflow triggers](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow) actually run the checks on both deployment branches.
3. Verify the [staging deployment](RAILWAY.md#release-the-web-app-or-api) or test build. Record the tested commit, checks and review URL or build identifier. Recheck if the candidate changes.
4. For an approved release, merge `staging` into `production`. Verify the delivered version and key flow. Check [database compatibility](../packages/db/MIGRATIONS.md) before rolling back application code.
