# Step 6: Build a feature in Plan Mode

**Pull request:** [#1](https://github.com/RichardHightower/inventory-management/pull/1)

## Outline

1. Enter Plan Mode with Shift+Tab and paste the Option A prompt.
2. Answer the clarifying questions and accept the plan.
3. Build the Restocking tab in its own worktree.
4. Test it in the browser, fix the defects that a review finds, and commit.

## Screenshots

![The Restocking tab: budget slider, totals, and recommended items](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/restocking.png)
*The Restocking tab: budget slider, totals, and recommended items*

![Place Order shows a confirmation with a link to Orders](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/restocking-placed.png)
*Place Order shows a confirmation with a link to Orders*

![Submitted Orders on the Orders tab, with lead time and delivery date](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/orders-submitted.png)
*Submitted Orders on the Orders tab, with lead time and delivery date*

## Instructions as given

Press Shift+Tab to enter Plan Mode. Claude proposes a plan and waits for approval before it writes code. Pick one option.

Option A, budget-based restocking tool. Paste:

```text
Build a new "Restocking" tab in the app. It should have:
1. A budget slider that lets the user set their available budget
2. Based on the budget, recommend items from the demand forecast to restock
3. A "Place Order" button that submits the restocking order
4. The submitted order should appear in the existing Orders tab with a new "Submitted Orders" section showing delivery lead time

Use the AskUserQuestion tool!
```

Answer Claude's clarifying questions, accept the plan, test in the browser, then iterate.

Option B, SaaS-style UI redesign. Part 1 creates a skill:

```text
I want to build a skill that redesigns a Vue 3 application's UI into a modern SaaS-style interface with a vertical navigation sidebar on the left instead of a top nav bar, consistent spacing, and a polished professional look.
```

Part 2 applies it:

```text
Use the frontend-design skill to redesign this inventory management app into a modern SaaS-style interface with:
1. Vertical navigation bar on the left side instead of the top
2. Clean, modern card layouts
3. Professional SaaS aesthetic

Use the AskUserQuestion tool!
```

Iterate with: `Add a collapsible sidebar with icons-only mode for smaller screens.` Test at http://localhost:3000.

## What was done

Option A (Restocking tab) was chosen. The step thread recommended it, because it uses the backend, the data, and the Orders tab together. The plan is saved and committed as `986ed5a` "docs: save plan plan-budget-based-restocking-tab" (9:58 a.m.), file `docs/plans/plan-budget-based-restocking-tab-2026-12-01.md`. The feature was built in a separate Claude Code session that Rick ran in the worktree.

**Result (10:09 a.m., from Rick's own Claude Code session in the worktree).**
The Restocking tab works in the browser. All 58 backend tests pass: 40 existing and 18 new.
- Worktree: `.claude/worktrees/restocking`, branch `feature/restocking`, created from `new_features`.
- Servers: the main-checkout servers were stopped with Rick's approval. The worktree servers run on ports 3000 and 8001. Test at http://localhost:3000/restocking.

Browser checks:
- Slider: the table and totals update on release. The total never goes above the budget. At the maximum, $9,850, all 8 items fit with $1.02 left.
- Place Order: creates the order and shows a confirmation with a link to Orders.
- Orders tab, Submitted Orders: shows the order, the 18-day lead time, and the delivery date Dec 19, 2026.
- Console: two errors, both there before the change: missing `favicon.ico` and missing `/api/tasks`.

Fixed after the first build:
- Money rounding: unit costs showed as whole dollars ($8.75 as "$9"). Restocking and Submitted Orders now show cents.
- Dates one day early: `formatDate` in `Orders.vue` showed `YYYY-MM-DD` dates a day early in US time zones. It now reads them as local dates.
- From the code review:
  1. The slider could not reach the full budget.
  2. A slow, older response could overwrite a newer one, and Place Order stayed enabled on a stale result.
  3. No error state when the first load failed. Submitted Orders showed "none yet" when its request failed.
  4. An infinite budget caused a server error on the GET endpoint.

Open items:
- A hand-written POST body `{"budget": Infinity}` still returns HTTP 500. A browser cannot send it, because `JSON.stringify` turns `Infinity` into `null`. A comment in `tests/backend/test_restocking.py` describes the fix.
- Board ticket #295: https://github.com/SpillwaveSolutions/planning-board/issues/295. `/board-report` waits until the commit exists, because it pushes the branch.

Commit (10:16 a.m.): Rick said "commit". The worktree session committed the feature as `70f2f6a` on `feature/restocking`. It has 11 files: `client/src/App.vue`, `client/src/api.js`, `client/src/locales/en.js`, `client/src/locales/ja.js`, `client/src/main.js`, `client/src/views/Orders.vue`, `client/src/views/Restocking.vue`, `server/data/demand_forecasts.json`, `server/main.py`, `server/mock_data.py`, `tests/backend/test_restocking.py`. No secrets, no `.agent-board.json`, and no lockfile. The session did not push.

Worktrees and branches after the commit:

| Folder | Branch | Commit | Role |
| --- | --- | --- | --- |
| `inventory-management/` (main checkout) | `new_features` | `986ed5a` | Rick's original checkout. No edits by the worktree session. |
| `inventory-management/.claude/worktrees/restocking/` | `feature/restocking` | `70f2f6a` | All the feature work. Rick's worktree session runs here. |

- `feature/restocking` starts from `new_features`, not `main`, because `new_features` was 2 commits ahead of `origin/main`.
- `986ed5a` was made by the plan hook when the plan was saved. It holds only the plan file.
- The session added `.claude/worktrees/` to `.git/info/exclude`, so the worktree folder stays out of `git status` in the main checkout. The exclude file is local only.
- Untracked in the main checkout: `.agent-board.json` and `docs/architecture.html`.
- Servers on the standard ports run the worktree code: backend on 8001 (PID 76349), frontend on 3000 (PID 69699). To run the main-checkout servers again, stop these two processes and start the servers with the commands in `CLAUDE.md`.
- Next steps offered: push and run `/board-report --project inventory-restocking` (posts to ticket #295), open a PR, or iterate in the browser.

## Corrections

The guide says "You may notice things aren't perfect". This run found real defects (rounding, time zone dates, stale responses, error states) through a code review pass. Add a code review prompt to the iteration part of the step. Possible issue to check: Part 1 builds a new skill, but Part 2 calls the `frontend-design` skill by name. The two names may not match.

---

Previous: [[Step 5: Architecture HTML page|Step-05-Architecture-Page]] · Next: [[Step 7: Context management|Step-07-Context-Management]]
