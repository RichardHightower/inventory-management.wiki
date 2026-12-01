# PR and worktree index

## Screenshots

![All workshop PRs on the fork](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr-list.png)
*All workshop PRs on the fork*

![gh pr list](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/term-pr-list.png)
*gh pr list*

![git worktree list](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/term-worktree-list.png)
*git worktree list*

All PRs are on Rick's fork, `RichardHightower/inventory-management`. Worktrees are under `inventory-management/.claude/worktrees/`.

| Step | Branch | Worktree | Commit | PR | State |
| --- | --- | --- | --- | --- | --- |
| 1 to 6, 11 | `new_features` | main checkout | `0f32971` | [#1](https://github.com/RichardHightower/inventory-management/pull/1) | Merged by Rick, 10:51 a.m. `claude-review` check passed after the PR #9 merge. |
| 6 | `feature/restocking` | `restocking` | `70f2f6a` | In #1 | Merged into `new_features`. |
| 10 | `add-claude-github-actions-...` | none | none | [#2](https://github.com/RichardHightower/inventory-management/pull/2) | Merged by Rick, 10:20 a.m. |
| 12 skill | `feature/vue-component-analyzer` | `vue-analyzer` | `e59c6d9` | [#3](https://github.com/RichardHightower/inventory-management/pull/3) | Merged by Rick, 10:35 a.m. |
| 12 subagent | `feature/debugger-agent` | `debugger` | `3dce75e` | [#5](https://github.com/RichardHightower/inventory-management/pull/5) | Merged by Rick, 10:43 a.m. |
| 12 hooks | `feature/prettier-hook` | `prettier` | `1d7a86a` | [#6](https://github.com/RichardHightower/inventory-management/pull/6) | Merged by Rick, 10:47 a.m. |
| 12 plugins | `feature/csv-export-epcc` | `csv-export` | `2bfb0d9` | [#4](https://github.com/RichardHightower/inventory-management/pull/4) | Merged by Rick, 10:41 a.m. |
| 12 agent teams | `feature/agent-team-audit` | `agent-team` | `c5d7701` | [#8](https://github.com/RichardHightower/inventory-management/pull/8) | Merged by Rick, 10:52 a.m. |
| Expert | `fix/reports-bug-bounty` | `bug-bounty` | `2552c8e` | [#7](https://github.com/RichardHightower/inventory-management/pull/7) | Merged by Rick, 10:48 a.m. |
| Make It Yours (desktop) | `feature/tauri-desktop` (base `new_features`) | `desktop` | `2a514e3` | [#11](https://github.com/RichardHightower/inventory-management/pull/11) | Open. |
| Make It Yours (docs v2) | `docs/design-docs-v2` (base `new_features`) | `docs-v2` | `82815ff` | [#9](https://github.com/RichardHightower/inventory-management/pull/9) | Merged by Rick, 10:50 a.m. |
| Errata fix | `ci/allow-claude-bot-reviews` | none | pending | [#10](https://github.com/RichardHightower/inventory-management/pull/10) | Merged by Rick, 10:52 a.m. |

`a026621` was `origin/main` after the PR #2 merge. Auto mode blocks agent merges, so Rick merges every PR himself. Rick asked for full docs in every PR description: the step, what was done, the commands, the results, the errata, the open items, and how to verify.
