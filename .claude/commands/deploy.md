---
allowed-tools: Read, Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git add:*), Bash(git commit:*), Bash(git push:*), Bash(gh api:*), Bash(curl:*)
argument-hint: [optional commit message]
description: Read DEPLOY.md and walk through deploying this site to GitHub Pages
---

## Context

- Deploy runbook: @DEPLOY.md
- Current git status: !`git status`
- Diff vs `origin/main`: !`git diff origin/main...HEAD`
- Recent commits: !`git log --oneline -5`

## Your task

The user has invoked `/deploy`. Walk them through the deploy steps in
`@DEPLOY.md`, executing each step in order.

For each step:

1. Quote or paraphrase the step from `DEPLOY.md` so the user sees the
   plan.
2. Run the shell command(s) for that step, **with one important rule**:
   pause and confirm with the user **before** the `git push` in step 3.
   Push is the public-facing action — the user wants a chance to abort.
3. Show the output and confirm whether the step succeeded before moving
   on. If a step fails, stop and ask the user how to proceed.

If the user supplied an argument, treat it as the commit message for
step 2: `$ARGUMENTS`. If not, draft a conventional-commit message from
the diff and ask the user to confirm before committing.

When all five steps pass, end with a one-line summary including the
live URL.
