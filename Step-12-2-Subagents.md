# Step 12, part 2: Debugger subagent

**Pull request:** [#5](https://github.com/RichardHightower/inventory-management/pull/5)

## Outline

1. Create `.claude/agents/debugger.md` with Read, Grep, Glob, and Bash.
2. Restart Claude Code so the agent loads.
3. Ask the agent to investigate the Dashboard console errors.

## Screenshots

![PR #5: the debugger subagent and its findings](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr5-debugger.jpg)
*PR #5: the debugger subagent and its findings*

## Instructions as given

Create the subagent:

```text
Create a new Debugger subagent that specializes in investigating runtime errors, reading stack traces, and suggesting fixes. It should have access to Read, Grep, Glob, and Bash tools.
```

Then test it:

```text
Use the debugger agent to investigate any console errors on the Dashboard page.
```

Rick added: "work on this one in a new worktree".

## What was done

The step thread wrote `.claude/agents/debugger.md` on branch `feature/debugger-agent`, worktree `.claude/worktrees/debugger`, commit `3dce75e` (not pushed). Agent definitions load only at session start, so the session ran the test through a general-purpose subagent with the role file pasted in.

## Result (10:26 a.m.)

The Debugger found:
- `GET /api/tasks` returns 404, called from `App.vue` line 35.
- `PurchaseOrderModal` is referenced in `Dashboard.vue` line 289 but was never created, and `/api/purchase-orders` has no server route.
- The "Formatting number" console logs come from `Reports.vue` lines 215 and 243.

PR #5 is open: https://github.com/RichardHightower/inventory-management/pull/5.

## Corrections

A new subagent is not available in the session that created it. Restart Claude Code before the test prompt, or the agent name does not resolve. Other notes:
- A subagent lives in `.claude/agents/<name>.md` (project) or `~/.claude/agents/` (personal). The repo already has a `.claude/agents/` folder.
- The test prompt needs the Dashboard open in a browser. The subagent has only Read, Grep, Glob, and Bash, so it cannot read the browser console itself. The main session must collect the console errors first (Playwright MCP or the built-in browser) and pass them in.
- Known console errors to expect, from steps 6 and 9: missing `favicon.ico` and `GET /api/tasks` returning 404 (called from `App.vue` on every page).

---

Previous: [[Step 12, part 1: Skills|Step-12-1-Skills]] · Next: [[Step 12, part 3: Hooks (Prettier on edit)|Step-12-3-Hooks]]
