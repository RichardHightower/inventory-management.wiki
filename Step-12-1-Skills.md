# Step 12, part 1: Skills

**Pull request:** [#3](https://github.com/RichardHightower/inventory-management/pull/3)

## Outline

1. Ask Claude to build a skill that analyzes Vue component structure.
2. Run the skill on `client/src`.
3. Open the skill on its own branch and PR.

## Screenshots

![The scanner output for client/src](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/term-vue-scan.png)
*The scanner output for client/src*

![PR #3 with the first-run findings](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr3.png)
*PR #3 with the first-run findings*

![The automatic Claude review on PR #3](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-claude-review-pr3.png)
*The automatic Claude review on PR #3*

## Instructions as given

Rick (10:22 a.m.) pasted the skills prompt from the step:

```text
I want to build a skill that analyzes Vue component structure and suggests optimizations for performance and code reuse.
```

Rick added: "add this to this historian... and then do it".

## What was done

The step thread built the skill `.claude/skills/vue-component-analyzer/` (`SKILL.md` plus `scripts/scan.py`) on branch `feature/vue-component-analyzer`, created from `main`, commit `e59c6d9`, worktree `.claude/worktrees/vue-analyzer`. It opened PR #3: https://github.com/RichardHightower/inventory-management/pull/3.

## Result (10:24 a.m.)

The skill ran on the app and found:
- Four `v-for` lists keyed by index: `Reports.vue` lines 28, 51, and 82, and `Orders.vue` line 57.
- `formatDate` copied in 6 components.
- A duplicate `formatCurrency` in `Spending.vue`.
- `Dashboard.vue` at 1,272 lines, a candidate to split.

Claude Code Review (step 10 workflow) reviewed PR #3 at 10:24 a.m.: "No issues found. Checked for bugs and CLAUDE.md compliance."

## Corrections

None to the guide. Notes:
- The guide's step 12 has six tabs (errata row 8). Only the skills tab is logged so far.
- Decide where the skill lives: `.claude/skills/<name>/SKILL.md` in the repo (shared through git) or `~/.claude/skills/` (personal, all projects). The repo already has a `.claude/skills/` folder.
- PR #1 is still open. Build the skill on a new branch or commit it after PR #1 merges, so PR #1 stays reviewable.

## Decision (10:23 a.m.)

Rick: "create a PR for it". The Vue component skill gets its own PR, separate from PR #1.

---

Previous: [[Step 11: Commit, push, and open a pull request|Step-11-Commit-Push-PR]] · Next: [[Step 12, part 2: Debugger subagent|Step-12-2-Subagents]]
