# Step 12, part 3: Hooks (Prettier on edit)

**Pull request:** [#6](https://github.com/RichardHightower/inventory-management/pull/6)

## Outline

1. Install Prettier in `client/` and add a `.prettierrc`.
2. Add a PostToolUse hook on Edit and Write in the project settings.
3. Test it with a deliberately messy function.

## Screenshots

![PR #6: the Prettier hook, with the before and after test](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr6-hooks.jpg)
*PR #6: the Prettier hook, with the before and after test*

## Instructions as given

Hooks are shell commands that run on Claude Code events, such as file edits and tool calls. Uses: format on save, log tool use, enforce code standards and pre-commit checks.

1. Install Prettier:

```bash
npm install --save-dev prettier
```

2. Configure the hook with `/hooks`, or add it to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_FILE_PATH\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

3. Test it:

```text
Add an extra function to api.js with deliberately messy formatting
```

The hook formats the file after Claude writes it.

Rick added: "another feature.. another worktree".

## What was done

The step thread installed Prettier in `client/` with a `.prettierrc`, and added the hook to the project settings. Branch `feature/prettier-hook`, worktree `.claude/worktrees/prettier`, commit `1d7a86a` (not pushed).

## Result (10:26 a.m.)

The hook works. The step thread tested it with a headless `claude -p` run that wrote messy code, and Prettier formatted the file. PR #6 is open: https://github.com/RichardHightower/inventory-management/pull/6. Its description lists the errata: `$CLAUDE_FILE_PATH`, global settings, the missing root `package.json`, and the `.prettierrc`.

## Corrections

Confirmed by the step thread at 10:26 a.m. (errata row 12):
- `$CLAUDE_FILE_PATH` is not set by Claude Code. A hook gets its event as JSON on stdin, and the edited file is in `.tool_input.file_path`. The repo's own `.claude/hooks/post-tool-use.sh` already reads stdin this way. Because of `|| true`, the guide's command fails silently and formats nothing. A working command: `jq -r '.tool_input.file_path' | xargs -I{} npx prettier --write "{}" 2>/dev/null || true`.
- `~/.claude/settings.json` applies the hook to every project on the machine. For a workshop repo, put it in `.claude/settings.json` (shared) or `.claude/settings.local.json` (personal, this project).
- The repo root has no `package.json`. Run `npm install --save-dev prettier` in `client/`. Otherwise npm creates a new `package.json` at the root.
- The guide calls the file `api.js`. Its path is `client/src/api.js`.

---

Previous: [[Step 12, part 2: Debugger subagent|Step-12-2-Subagents]] · Next: [[Step 12, part 4: Plugins (epcc-workflow)|Step-12-4-Plugins]]
