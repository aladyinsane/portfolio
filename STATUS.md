Tier: Running
What runs: live site at laurenchaplinski.com, deploys from main.

# Status

## Waiting on Lauren
(none)

## In progress
- Make the PR preview skip its deploy when the Azure token is missing, as the workflow comment says it does; one PR, in a fresh session and worktree `C:\dev\portfolio-wt\preview-skip`. Today the `skip_deploy_on_missing_secrets` input does nothing: the pinned action version doesn't declare it. The session first confirms that from a past Dependabot PR run, then makes the smallest fix (likely a step `if:` on whether the token is set, keeping the pinned SHA) and says why. Produces: the PR, a fresh qa-peer pass. Check: the PR's "Deploy PR preview" check passes and posts a preview link.

## Ready
(none)

## Done
- PR 35 merged 2026-11-20: `Azure/static-web-apps-deploy` pinned to a commit SHA.
