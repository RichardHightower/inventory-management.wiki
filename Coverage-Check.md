# Coverage check against the guide

Rick pasted the full guide at 10:59 a.m. It is saved as `workshop-guide.md` next to this file. Each item compared with this log:

| Guide item | Points | Status | Evidence |
| --- | --- | --- | --- |
| Step 1: Fork and clone | 10 | Done | Fork, clone, `new_features`. |
| Step 2: Launch Claude Code | 10 | Done, with a deviation | The step session ran from `~/articles` (P1). |
| Step 3: Run locally | 15 | Done | Both servers HTTP 200. |
| Step 4: CLAUDE.md | 15 | Done | `05c02e0`. |
| Step 5: Explore the codebase | 20 | Done | `architecture-overview.html`, redone in `168b967` and PR #9. |
| Step 6: Build a feature, Option A | 30 | Done | Restocking tab, `70f2f6a`, PR #1. |
| Step 6: Option B (SaaS redesign) | (choose one) | Not done | The guide asks for one option. Option A was chosen. |
| Step 7: Context management | 10 | Done | Rick ran `/context` and `/compact` himself. |
| Step 8: Add Playwright MCP | 15 | Partly done | The step thread checked the command. No proof that `claude mcp add` ran. Rick's `/mcp` shows only the project entry. |
| Step 9: Playwright test | 20 | Partly done | `/mcp` check done by Rick. The tab test used the built-in browser, not the Playwright MCP (P5). |
| Step 10: GitHub App | 15 | Done | PR #2, merged by Rick. |
| Step 11: Commit, push, PR, review, merge | 20 | Done | PR #1 merged. The first auto review failed (P16). It passed after PR #9. |
| Step 12, Tab 1: Skills | part of 25 | Done | PR #3. |
| Step 12, Tab 2: Subagents | part of 25 | Done | PR #5. |
| Step 12, Tab 3: Hooks | part of 25 | Done | PR #6. |
| Step 12, Tab 4: Plugins | part of 25 | Done | PR #4. |
| Step 12, Tab 5: Agent teams | part of 25 | Done, with a substitute | PR #8. Subagents with SendMessage, not a real team (P15). |
| Step 12, Tab 6: Worktrees (dark mode toggle prototype) | part of 25 | Not done | Worktrees were used for every step 12 item, but the dark mode toggle prompt was not run on the web app. PR #11 has a theme switch in the desktop app only. |
| Expert: Reports bug bounty | 25 | Done | PR #7, 25 bugs. |
| Expert: Backlog stretch goal | (stretch) | Done | PR #7, 6 Backlog bugs. Product names stay in English. |
| Make It Yours | 0 | Done | CSV export (PR #4), design docs v2 (PR #9), Tauri desktop (PR #11, open). |

Not yet done: Step 6 Option B (optional), Step 8 proof, Step 9 with the real Playwright MCP, and Step 12 Tab 6.
