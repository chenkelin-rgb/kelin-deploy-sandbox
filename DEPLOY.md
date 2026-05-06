# Deploy runbook — kelin-deploy-sandbox

This site is a static page deployed via **GitHub Pages from the `main`
branch, root folder**. There is no build step. To deploy, you push to
`main` and GitHub re-publishes the site.

**Live URL:** https://chenkelin-rgb.github.io/kelin-deploy-sandbox/

## Steps

1. **Confirm what's about to deploy.** Run:
   ```bash
   git status
   git diff origin/main...HEAD
   ```
   Make sure the changes are what you expect. Nothing in this repo is
   secret, but the page is public the moment it ships.

2. **Commit local changes.** Stage and commit using a conventional-commit
   message (e.g. `feat: add about section`):
   ```bash
   git add <files>
   git commit -m "<type>: <message>"
   ```
   Skip this step if you have nothing to commit.

3. **Push to `main`.** This is the actual deploy trigger:
   ```bash
   git push origin main
   ```
   GitHub Pages picks up the push automatically.

4. **Wait for the Pages build to finish.** Usually 20–60 seconds. Check
   build status with:
   ```bash
   gh api repos/chenkelin-rgb/kelin-deploy-sandbox/pages/builds/latest \
     --jq '{status, error: .error.message, updated_at}'
   ```
   Status should be `built`. If `errored`, the JSON shows the cause.

5. **Verify the live site responds.**
   ```bash
   curl -I https://chenkelin-rgb.github.io/kelin-deploy-sandbox/
   ```
   Expect HTTP `200`. Open the URL in a browser to eyeball the change.

## Rollback

If the live site is broken, revert the last commit and push again:

```bash
git revert HEAD
git push origin main
```

The previous version is live again after the next Pages build.
