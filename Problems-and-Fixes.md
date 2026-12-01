# Problems and fixes

Every problem hit during the workshop run, with its symptom, cause, and fix. Times are Pacific.

| # | When | Symptom | Cause | Fix |
| --- | --- | --- | --- | --- |
| P1 | Step 2, 9:48 | The Claude session ran in `~/articles`, not in the clone. | The remote session started in its own folder. | It reached the clone by its full path. To match the step, run `claude` inside `inventory-management`. |
| P2 | Step 3 | The app pages had other names than the guide lists. | The guide is out of date. | Errata row 7. |
| P3 | Step 5, 9:55 | Two architecture pages in `docs/` (`architecture.html`, `architecture-overview.html`). | Two sessions ran the same prompt. | Use `architecture-overview.html`. Delete or ignore the other before you commit. |
| P4 | Step 5, 9:56 | The diagrams on the architecture page were hard to read. | Plain HTML and Mermaid diagrams with low contrast. | Redone with imagen (`168b967`), then again with more figures in PR #9. |
| P5 | Step 9, 10:06 | The step session could not use the Playwright MCP. | A session loads MCP servers only at start, and a remote session cannot restart itself. | Used the built-in browser for the test. Rick checked `/mcp` in his own session. |
| P6 | Step 9 | `/mcp` showed a warning for the `github` server. | `GITHUB_PERSONAL_ACCESS_TOKEN` is not set. | Set the variable, or ignore the server. The workshop uses the GitHub App instead. |
| P7 | Step 10 | The step thread could not run `/install-github-app`. | The command is interactive with a browser sign-in. | Rick ran it himself and merged PR #2. |
| P8 | Step 11, 10:03 | `gh pr create` would open the PR on beck-source. | The clone has an `upstream` remote, and `gh` targets it by default. | Use `gh pr create --repo RichardHightower/inventory-management --base main`. |
| P9 | Step 11, 10:07 | The Spillwave repo could not be made private. | `SpillwaveSolutions/inventory-management` is a fork of a public repo, and GitHub does not allow private forks of public repos. | Create a new private repo, or use "Leave fork network" in the repo settings and then make it private. Rick chose his public fork as the PR target (10:15). |
| P10 | Step 11 and later | Auto mode blocked `gh repo create` twice and `gh pr merge` once. | Auto mode needs a sentence from the user that names the action. | Rick names the action in his own words, or does it himself. Rick merges every PR. |
| P11 | Step 11 | PR #1 got no automatic review. | PR #1 was opened before the review workflow (PR #2) was merged. | Push a new commit or comment `@claude review`. |
| P12 | Step 12 subagent | The new Debugger agent could not be called in the session that created it. | Agent files load only at session start. | Ran its role file through a general-purpose subagent. Errata row 13. |
| P13 | Step 12 hooks | The guide's Prettier hook formats nothing, with no error. | `$CLAUDE_FILE_PATH` is not set. Hooks get JSON on stdin. `|| true` hides the failure. | Read `.tool_input.file_path` with `jq`. Put the hook in project settings. Install Prettier in `client/`. Errata row 12. |
| P14 | Step 12 plugins | `epcc-workflow` loads 0 hooks. | The plugin's `hooks/auto_recovery.json` points to scripts that do not exist. | None needed for the CSV export. Report it to the plugin repo. |
| P15 | Step 12 agent teams | Headless `claude -p` could not create a team. | No team-creation tool in headless mode, even with the flag. | Three named subagents with SendMessage. Errata row 14. |
| P16 | 10:46 | PR #1 `claude-review` check failed. | `claude[bot]` pushed `0f32971`, and `claude-code-action` refuses bot actors. | Human push (PR #9 merge, 10:50). PR #10 adds `allowed_bots: 'claude'`. Errata row 16. |
| P17 | 10:45 | A Finder "drag to Applications" window opened on every Tauri build. | `bundle.targets: "all"` builds a DMG, and `bundle_dmg.sh` opens Finder. | Use `"targets": ["app"]` or `tauri dev`. Ejected the DMGs. `/Applications/Catalyst Inventory.app` remains. Errata row 15. |
| P18 | 10:51 | PR #8 had a merge conflict. | `.claude/settings.json` changed in both the Prettier hook PR (merged) and the agent teams PR. | Kept both entries in `c5d7701`. |
| P19 | Step 6 | The main-checkout servers stopped (exit code 143). | A worktree session took ports 3000 and 8001 and killed the old servers (with Rick's approval). | Before you start servers, check what serves the port with `lsof -i :3000` and `git worktree list`. Use spare ports (for example 3003 and 8003) for a second worktree. |
| P20 | Step 6 | `{"budget": Infinity}` in a hand-written POST returns HTTP 500. | The server does not reject non-finite numbers on POST. | Open. The fix is in a comment in `tests/backend/test_restocking.py`. |
| P21 | Steps 5, 6, 9 | `GET /api/tasks` returns 404 on every page. `PurchaseOrderModal` and `/api/purchase-orders` do not exist. | Planted or unfinished app code. | Open. Found by step 5 and the Debugger (PR #5). |
| P22 | Step 12 and later | The built-in browser pane refused `127.0.0.1:8765`. | The pane allows `localhost` origins but refused that `127.0.0.1` address. | Use `localhost` with a spare port (3002 and 3003 worked). |
| P23 | Step 12 | Agents from the inventory repo could not load in the step session. | Agents load only at session start, and only from the session's own repo. | Run a general-purpose subagent with the role file, or start a new session in the repo. |
| P24 | Step 12 | A headless `claude -p` worktree session could not build. | Its `--allowedTools` list did not allow `npm install`. | Allow `npm install` in the list, or run it before you start the session. |
| P25 | Every worktree | A new worktree has no `node_modules` or `.venv`. | Git worktrees share history, not untracked install folders. | Run `npm install` in `client/` and `uv sync` in `server/` in each new worktree. |
| P26 | Step 9 and later | Playwright was not available as a global command. | Playwright is not installed globally on the Mac. | Use the built-in browser pane or the Playwright MCP. |
| P27 | PR #9 | `imagen-infographic render` has no `--feedback` option. | Not supported by the tool. | Edit the spec and render again. A checklist visual reads as "done", so use other icons for open items. |
| P28 | Tauri, 10:57 | MCP bridge screenshots showed stale or mixed frames. | The capture ran during a theme or route change. | Wait about 2 seconds, check the active tab and `data-theme` in the DOM, and review each shot by eye. Two shots retaken. |
| P29 | Tauri | The headless session could not edit `.mcp.json`. | The harness treats `.mcp.json` as a sensitive file. | The main session added the `tauri` entry (`@hypothesi/tauri-mcp-server@0.12.0`). |
| P30 | Tauri | `screencapture` of the native window failed. | The terminal has no macOS Screen Recording permission. | The MCP shots show web content only. Grant Screen Recording to capture the window frame. |
| P31 | Tauri | `src-tauri/Cargo.lock` is not tracked. | The root `.gitignore` ignores `*.lock`. The lock file was copied from motion. | Add `!src-tauri/Cargo.lock` to `.gitignore` if the build must be reproducible. |
