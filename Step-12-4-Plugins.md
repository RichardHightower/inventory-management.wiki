# Step 12, part 4: Plugins (epcc-workflow)

**Pull request:** [#4](https://github.com/RichardHightower/inventory-management/pull/4)

## Outline

1. Add the AWS plugin marketplace and install `epcc-workflow`.
2. Run `/epcc-code Add a CSV export button to the inventory page`.
3. Check the export in the browser and open a PR.

## Screenshots

![The Export CSV button on the Inventory page](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/inventory-export-csv.png)
*The Export CSV button on the Inventory page*

![PR #4 with the write-up of all 14 plugins](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/gh-pr4-plugins.jpg)
*PR #4 with the write-up of all 14 plugins*

## Instructions as given

Plugins are community-built packages that bundle slash commands, skills, and conventions into installable workflows. Uses: team or org-wide workflows, standard CI/CD patterns, domain-specific commands.

1. Add the marketplace:

```text
/plugin marketplace add https://github.com/aws-solutions-library-samples/guidance-for-claude-code-with-amazon-bedrock
```

2. Install a workflow:

```text
/plugin install epcc-workflow
```

3. Use the workflow:

```text
/epcc-code Add a CSV export button to the inventory page
```

Rick added: do it in another worktree, in a new PR, "and do a short write up in the PR on what each plugin is and a bit about its history and scope".

## What was done (10:28 a.m.)

The step thread runs each item as a headless `claude -p` session in its own worktree under `.claude/worktrees/`.
1. Added the marketplace at local scope: `claude plugin marketplace add <url> --scope local`. Its name is `aws-claude-code-plugins`.
2. Installed `epcc-workflow` version 2.1.0: `claude plugin install epcc-workflow@aws-claude-code-plugins --scope local`. It adds 7 commands and 12 agents, about 1.9k tokens per session.
3. `/epcc-code` for the CSV export runs on branch `feature/csv-export-epcc`.

## Result (10:31 a.m.)

The CSV export is done: commit `2bfb0d9` "Add an Export CSV button to the Inventory page", PR #4: https://github.com/RichardHightower/inventory-management/pull/4. Check: with the San Francisco filter, the page shows 12 rows and the CSV has 13 lines (a header plus 12 rows). The PR description has the write-up Rick asked for, covering all 14 plugins in the marketplace.

## Corrections

The plugin's `hooks/auto_recovery.json` points to scripts that do not exist, so 0 hooks load. The guide's `/plugin install epcc-workflow` needs the `@aws-claude-code-plugins` suffix in the CLI form. Other notes:
- `/plugin` is interactive. A remote session can use the CLI form instead: `claude plugin marketplace add <url>` and `claude plugin install epcc-workflow@<marketplace-name>`.
- If more than one marketplace has a plugin with that name, the install needs the `@<marketplace-name>` suffix.
- The plugin is third-party code from an AWS samples repo. Read its commands and hooks before it runs in the repo.
- The inventory page is `client/src/views/Inventory.vue`.

---

Previous: [[Step 12, part 3: Hooks (Prettier on edit)|Step-12-3-Hooks]] · Next: [[Step 12, part 5: Agent teams|Step-12-5-Agent-Teams]]
