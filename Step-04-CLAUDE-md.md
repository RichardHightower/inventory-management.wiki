# Step 4: CLAUDE.md

**Pull request:** [#1](https://github.com/RichardHightower/inventory-management/pull/1)

## Outline

1. Print the project file with `@CLAUDE.md`.
2. Add the rule "Always document non-obvious logic changes with comments".
3. Learn where each memory file lives, with the corrected table.

## Instructions as given

The repo already has a `CLAUDE.md`. For a new project, run `/init`. Exercises:

1. `Print out exactly what is in @CLAUDE.md`
2. Add the rule "Always document non-obvious logic changes with comments" by one of three methods: `#` Memory Mode, edit in your editor, or ask Claude to edit the file.

The step ends with a memory table of file locations and scopes.

## What was done

1. Claude printed `CLAUDE.md` (79 lines: stack, filter system, API endpoints, common issues, subagent and MCP rules).
2. Claude added the rule in a new "Code comments" section (Method 3). The same edit changed headings to sentence case and removed an em dash.
3. Commit `05c02e0` "Add the code comment rule to CLAUDE.md" on `new_features`.

## Result

`CLAUDE.md` line 29 holds the rule.

## Corrections

Errata rows 2 to 5. The rule edit is committed, not a local change. The correct memory table:

| File | Scope |
| --- | --- |
| `./CLAUDE.md` | Project, shared through git |
| `./.claude/CLAUDE.md` | Project, shared through git (alternative location) |
| `./.claude/rules/*.md` | Project rules by topic |
| `./CLAUDE.local.md` | Personal, this project only |
| `~/.claude/CLAUDE.md` | Personal, all projects |

---

Previous: [[Step 3: Install dependencies and run the servers|Step-03-Run-the-App]] · Next: [[Step 5: Architecture HTML page|Step-05-Architecture-Page]]
