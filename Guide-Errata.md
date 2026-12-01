# Guide errata

| # | Step | Guide says | Correct |
| --- | --- | --- | --- |
| 1 | 4 | "The Catalyst Components project" | Not an error. Catalyst Components is the app brand (`client/src/locales/en.js`). The site review flagged it as a leftover name. That flag was wrong. |
| 2 | 4 | `./.claude/CLAUDE.md` is "Personal, all projects" | `~/.claude/CLAUDE.md` (home folder) is personal for all projects. `./.claude/CLAUDE.md` is a project file. |
| 3 | 4 | `/memory` writes to your personal `./.claude/CLAUDE.md` | `/memory` opens the memory files so you can pick one to edit. |
| 4 | 4 | "Claude has 2 persistent memory systems but ... the same place" | The sentence contradicts itself. The table lists four file locations. |
| 5 | 4 | `#` Memory Mode is the recommended method | Current Claude Code versions do not have `#` memory mode. Use `/memory`, an editor, or ask Claude. The keyboard shortcut table on the guide home page also lists `#`. |
| 6 | Prereqs | Playwright MCP install is in Step 9 | It is in Step 8. Fixed in the guide version of 10:59 a.m. |
| 7 | 3 | App pages: Dashboard, Inventory, Orders, Spending, Demand, Backlog | The running app shows Overview, Inventory, Orders, Finance, Demand Forecast, Reports. |
| 8 | 12 | "Five powerful features" | The step has six tabs. Fixed in the guide version of 10:59 a.m. ("powerful Claude Code features", six tabs). |
| 9 | Make It Yours | Attendees covered "writing tests" | No step has attendees write tests. |
| 10 | Several | Doc links to `docs.anthropic.com` | Point all doc links to `code.claude.com`. |
| 11 | 8 / 9 | Step 8 adds the Playwright MCP | Step 9 says the repo `.mcp.json` already configures it. Step 8 makes a second, local-scope `playwright` entry that overrides the pinned project entry. |
| 12 | 12 (hooks) | Hook command uses `$CLAUDE_FILE_PATH` and goes in `~/.claude/settings.json` | Read the file path from the JSON on stdin (`.tool_input.file_path`). Put the hook in the project `.claude/settings.json`. Install Prettier in `client/`. |
| 13 | 12 (subagents) | Create the Debugger subagent, then test it right away | A new agent file loads only at session start. Restart Claude Code before the test prompt. |
| 14 | 12 (agent teams) | Run the team prompt after you set the flag | Headless `claude -p` has no team-creation tool even with the flag. Use an interactive session. |
| 15 | Make It Yours (Tauri) | Not in the guide | Tauri `bundle.targets: "all"` builds a DMG on macOS and opens a Finder window on every build. Use `["app"]` or `tauri dev` for test builds. |
| 16 | 10 / 11 | After `@claude` pushes to a PR, the review runs again | A push by `claude[bot]` makes the review check fail (non-human actor). Push as a human next, or add `allowed_bots: 'claude'` to the workflow. |
| 17 | 12, Tab 6 | Worktrees documentation link | It points to git-scm.com, not to the Claude Code docs for worktrees. |
| 18 | Make It Yours | "change the colour palette" | American spelling is "color". |
| 19 | Troubleshooting | `#` in the Keyboard Shortcuts table | Same as row 5. Current Claude Code has no `#` memory mode. |
| 20 | 11 | "Merge your PR before moving to the next step" | Step 12 work then branches from `main`. A PR still open from step 11 leaves later branches without the step 6 feature. |

Checked and not an error: the troubleshooting table uses `/start`. The repo ships `.claude/commands/start.md`, so `/start` works.
