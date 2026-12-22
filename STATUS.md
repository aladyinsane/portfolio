Tier: Running
What runs: live site at laurenchaplinski.com, deploys from main.

# Status

## Waiting on Lauren
- Merge [PR 36](https://github.com/aladyinsane/portfolio/pull/36): updates `parse5` to 8.1.1 and clears the 3 high npm findings. Lockfile only, built site identical, fresh qa-peer passed 2026-12-21.

## In progress
(none)

## Ready
- Update `css-what` in `package-lock.json` to clear its 2 open medium Dependabot alerts. GitHub reported them on a push on 2026-12-14; no PR was open for them.
- Drop the PR-preview skip fix: the input already works. The pinned action (1a947af) warns that `skip_deploy_on_missing_secrets` is an unexpected input but still hands it to its container, which honors it: 9 Dependabot preview runs on 2026-11-15, on that SHA, skipped the upload and passed; one before the input (43539338834) failed. A fresh qa-peer confirmed.
- Look at pinning the deploy client image too. PR 35's SHA pin freezes the action's Dockerfile, but that file pulls `mcr.microsoft.com/appsvc/staticappsclient:stable`, a mutable tag, so the deploy code can change under the pin.
- Try `env: SKIP_DEPLOY_ON_MISSING_SECRETS: true` (Microsoft's documented form) in place of the `with:` input in `pr_preview`, to drop the "Unexpected input" warning on every PR preview run. Untested; the current form works.

## Done
