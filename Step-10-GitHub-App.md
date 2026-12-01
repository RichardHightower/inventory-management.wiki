# Step 10: Install the Claude GitHub App

**Pull request:** [#2](https://github.com/RichardHightower/inventory-management/pull/2)

## Outline

1. Run `/install-github-app` and sign in on GitHub.
2. Enable the @Claude and Claude Code Review workflows.
3. Merge the workflow PR.

## Screenshots

![PR #2 adds the Claude Code GitHub workflows](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr2-github-app.jpg)
*PR #2 adds the Claude Code GitHub workflows*

## Instructions as given

The GitHub App connects Claude Code to your GitHub account. Claude can then read and write pull requests, review code, and run from the cloud. Install it now so it is active for the PR in the next step.

1. Inside Claude Code, run:

```text
/install-github-app
```

2. Enable both workflows when Claude asks:
   - @Claude Code: tag `@claude` in issues and PR comments to get help.
   - Claude Code Review: automatic code review on every new PR.
3. Follow the browser flow to authorize the GitHub App on your forked `inventory-management` repo. Authorize the fork, not the upstream repo.
4. Claude opens a pre-filled PR that adds the GitHub Actions workflow files. Open that PR in your browser and merge it.

After the merge, a new PR gets an automatic review comment, and `@claude` in an issue or PR comment calls Claude.

## What was done

Rick ran `/install-github-app` himself, because the command is interactive. The install opened PR #2, "Add Claude Code GitHub Workflow", which adds `.github/workflows/claude.yml` and `.github/workflows/claude-code-review.yml`. Rick merged PR #2 at 10:20 a.m.

## Result

Done. Both workflows are live on the fork. The `@claude` workflow answered on PR #1 at 10:21 a.m. Claude Code Review posted "No issues found" on PR #3 at 10:24 a.m.

## Corrections

None to the guide. Notes:
- Confirmed: `/install-github-app` is interactive with a browser sign-in. A remote session cannot complete it.
- The workflows need an Anthropic API key or Claude OAuth token stored as a repository secret on the fork. The install flow normally sets it.
- Merging the workflow PR is Rick's action. Agents do not merge.

---

Previous: [[Step 9: Use the Playwright MCP to test the app|Step-09-Test-with-Playwright]] · Next: [[Step 11: Commit, push, and open a pull request|Step-11-Commit-Push-PR]]
