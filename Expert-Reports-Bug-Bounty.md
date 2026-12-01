# Expert challenge: Reports page bug bounty

**Pull request:** [#7](https://github.com/RichardHightower/inventory-management/pull/7)

## Outline

1. Find the bugs by looking: language, filters, and the console.
2. Paste the bug bounty prompt and let Claude find all of them.
3. Fix the Backlog page as the stretch goal.
4. Check the fixes in the browser.

## Screenshots

![Before: the Reports page](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/before-reports-en.png)
*Before: the Reports page*

![Before: in Japanese, the Reports page stays in English](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/before-reports-ja.png)
*Before: in Japanese, the Reports page stays in English*

![Before: the filters do not change the Reports data](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/before-reports-filtered.png)
*Before: the filters do not change the Reports data*

![After: the fixed Reports page](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/after-reports-en.png)
*After: the fixed Reports page*

![After: the Reports page in Japanese, with yen amounts](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/after-reports-ja.png)
*After: the Reports page in Japanese, with yen amounts*

![After: a Location filter changes the data](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/after-reports-filtered.png)
*After: a Location filter changes the data*

![Stretch goal: the Backlog page in Japanese](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/backlog-ja.png)
*Stretch goal: the Backlog page in Japanese*

## Instructions as given

The Reports page has several bugs. Find them visually, then fix them with Claude Code.

Part 1, discover the bugs (about 2 minutes), with the app at http://localhost:3000:
- Switch the language with the switcher at the top right. Go through the pages. Compare the Reports page.
- Set a Time Period filter (for example "January") or a Warehouse filter (for example "San Francisco"). Check whether the Reports page responds.
- Open DevTools (F12 or Cmd+Option+I), go to Console, and click around the Reports page.

You should find at least 3 categories of bugs.

Part 2, fix the bugs (about 3 to 5 minutes). Paste:

```text
The Reports page (/reports) has multiple bugs compared to the rest of the app. I found that:
1. It doesn't translate to Japanese when I switch languages
2. It ignores the global filter bar
3. It spams the browser console with debug logs
Investigate the Reports page code, identify ALL the issues (there are more than these 3), and fix them. Look at how other pages like Dashboard and Orders are implemented for reference.
```

Claude reads `Reports.vue`, compares it with `Dashboard.vue`, finds the bugs (8 or more), refactors the component to the app's patterns, and fixes the "Reports" nav tab translation in `App.vue`. Verify at http://localhost:3000/reports: language switching works, filters update the data, no `console.log` spam, and the code uses the Composition API.

Stretch goal: fix the Backlog page (`/backlog`). All its strings are hard-coded English instead of `t()` calls.

Rick added: do it in a new worktree and a new PR, and "document all of the bugs that you find".

## What was done (10:28 a.m.)

The step thread reproduced the bugs:
- In Japanese, the Reports page and its nav tab stay in English.
- The Reports data ignores the filters.
- The console fills with "Formatting number" and "Formatting month" logs.

The fix runs on branch `fix/reports-bug-bounty`, with the Backlog stretch goal. The bug list goes to `docs/bug-bounty-reports.md`.

## Result (10:37 a.m.)

Commit `2552c8e` "Fix the Reports page bugs and translate the Backlog page", PR #7: https://github.com/RichardHightower/inventory-management/pull/7.
- 25 bugs fixed: 19 on Reports and 6 on Backlog. The full list is in `docs/bug-bounty-reports.md` on the branch.
- The Q4 fulfillment number (35.5%) was a backend bug: shipped orders did not count as fulfilled.
- 51 backend tests pass. Browser check on test ports 3003 and 8003.
- Open item: Backlog product names stay in English.

## Corrections

Pending. Notes to check:
- Step 5 found that `Backlog.vue` has no route and no nav link. `/backlog` does not load until a route is added, so the stretch goal needs a route first.
- Bugs already seen on Reports in earlier steps: "Formatting number" console logs from `Reports.vue` lines 215 and 243 (Debugger, step 12), and `v-for` lists keyed by index at `Reports.vue` lines 28, 51, and 82 (Vue skill, step 12).

---

Previous: [[Step 12, part 5: Agent teams|Step-12-5-Agent-Teams]] · Next: [[Make It Yours: Tauri desktop app|Make-It-Yours-Desktop-App]]
