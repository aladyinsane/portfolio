Tier: Running
What runs: live site at laurenchaplinski.com, deploys from main.

# Status

## Waiting on Lauren
(none)

## In progress
(none)

## Ready
- Wait for a new `svgo`, then update it to clear the `css-what` alerts and the `domutils` ones, now rated high (seen 2026-12-22; together the 6 npm findings left after PR 38). The fix is in css-what 8.1.0, but the latest svgo (4.1.0) only allows 7.x, so Dependabot's update runs fail (checked 2026-12-21). npm's forced fix would downgrade Astro.
- Drop the PR-preview skip fix: the input already works. The pinned action (1a947af) warns that `skip_deploy_on_missing_secrets` is an unexpected input but still hands it to its container, which honors it: 9 Dependabot preview runs on 2026-11-15, on that SHA, skipped the upload and passed; one before the input (43539338834) failed. A fresh qa-peer confirmed.
- Look at pinning the deploy client image too. PR 35's SHA pin freezes the action's Dockerfile, but that file pulls `mcr.microsoft.com/appsvc/staticappsclient:stable`, a mutable tag, so the deploy code can change under the pin.
- Try `env: SKIP_DEPLOY_ON_MISSING_SECRETS: true` (Microsoft's documented form) in place of the `with:` input in `pr_preview`, to drop the "Unexpected input" warning on every PR preview run. Untested; the current form works.

## Done
- 2026-12-22: Updated `semver` and fixed the README section about the removed `ci.yml` ([PR 38](https://github.com/aladyinsane/portfolio/pull/38), merged and deployed; live pages load). A fresh qa-peer passed it.
- 2026-12-22: A push that changes only STATUS or HISTORY no longer redeploys the site ([PR 37](https://github.com/aladyinsane/portfolio/pull/37), merged and deployed). A fresh qa-peer passed it. If a deploy fails, rerun only the latest run: an older one puts an older site back.
- 2026-12-21: `parse5` updated to 8.1.1, clearing the 3 high npm findings ([PR 36](https://github.com/aladyinsane/portfolio/pull/36), merged and deployed). A fresh qa-peer passed it. Branch and worktree deleted.
