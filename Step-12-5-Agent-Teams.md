# Step 12, part 5: Agent teams

**Pull request:** [#8](https://github.com/RichardHightower/inventory-management/pull/8)

## Outline

1. Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` in the project settings.
2. Ask for a team of three: security, performance, and UX.
3. Let them challenge each other's ratings, then write one action plan.

## Instructions as given

Agent teams coordinate several Claude Code instances. Subagents report back to one parent. Teammates share a task list, investigate on their own, and message each other directly. Uses: research and review from several viewpoints, debugging with competing hypotheses, cross-layer work with one owner per layer.

1. Enable the experimental feature. Run `/config`, select Edit settings, and add:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

2. Restart Claude Code and paste:

```text
Create an agent team with 3 teammates to audit this inventory management app from different angles:
- Security Auditor: find vulnerabilities (injection, auth issues, data exposure)
- Performance Analyst: find bottlenecks (slow queries, unnecessary re-renders, large payloads)
- UX Reviewer: find usability issues (accessibility, responsive design, error handling)

Have them investigate in parallel, share findings with each other, and challenge each other's severity ratings. Produce a single prioritized action plan at the end.
```

3. Press Shift+Down to move between teammates and see their progress. The lead combines the findings into one report.

Rick added: do it in a new worktree, in a new PR.

## What was done (10:28 a.m.)

The `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` flag is in the worktree's project `.claude/settings.json`. The audit runs headless on branch `feature/agent-team-audit`. The output goes to `docs/audit-action-plan.md`.

## Result (10:37 a.m.)

Commit `c350a36`, PR #8: https://github.com/RichardHightower/inventory-management/pull/8. The action plan in `docs/audit-action-plan.md` has 0 Critical, 6 High, 23 Medium, and 7 Low findings. The challenge round changed 7 severity ratings.

## Corrections

A headless `claude -p` session had no team-creation tool, even with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. The step thread used three named subagents that messaged each other with SendMessage instead. Real teammates (and Shift+Down) need an interactive session. Other notes:
- `/config` in the current CLI opens a settings panel. To add an `env` entry, edit `settings.json` directly (`~/.claude/settings.json` for all projects, or `.claude/settings.local.json` for this repo).
- The flag takes effect only after a restart. A remote session cannot restart itself, so Rick may need to run this step in his own terminal.
- The audit produces a report, not code. The PR needs a file to commit, for example `docs/audit/<date>-agent-team-audit.md`.

---

Previous: [[Step 12, part 4: Plugins (epcc-workflow)|Step-12-4-Plugins]] · Next: [[Expert challenge: Reports page bug bounty|Expert-Reports-Bug-Bounty]]
