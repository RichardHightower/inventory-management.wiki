# Step 5: Architecture HTML page

**Pull request:** [#1](https://github.com/RichardHightower/inventory-management/pull/1)

## Outline

1. Ask Claude to investigate the repo and write an HTML architecture page.
2. Open the page in a browser.
3. Redo the diagrams with imagen when they are hard to read.

## Screenshots

![Top of docs/architecture-overview.html](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/docs-architecture-top.png)
*Top of docs/architecture-overview.html*

![Middle of the page: data flow and restocking](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/docs-architecture-mid.png)
*Middle of the page: data flow and restocking*

![Lower part of the page: views and endpoints](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/docs-architecture-low.png)
*Lower part of the page: views and endpoints*

## Instructions as given

Paste this prompt:

```text
I want to understand this codebase. Investigate the project and create a simple, professional HTML-based architecture page showing the system architecture, tech stack, and data flow. Then open the file in a browser window.
```

Claude explores the tree, reads key files, writes an HTML page with a diagram of the Vue 3 frontend, the FastAPI backend, and the JSON data flow, and opens it in a browser.

## What was done

1. Claude read the repo structure and key files.
2. Claude wrote `docs/architecture-overview.html` (untracked).
3. Claude opened the page in Rick's default browser.

## Result

Done at 9:55 a.m. The page has an architecture diagram, the tech stack, the data flow for a filter change, and a table of which view calls which endpoint. Findings for a new developer:
- `api.js` calls `/api/tasks` and `/api/purchase-orders`. The server has no routes for them, so the calls return 404.
- `Backlog.vue` exists, but no route or nav link points to it.

A second file, `docs/architecture.html`, was written at 9:54 a.m. by another session. The historian thread did not write it. Both files are untracked. Pick one before you commit.

## Follow-up (9:56 a.m.)

Rick found the diagrams on the page hard to read. He asked for them to be redone with the imagen, imagen-diagrams, and infographic skills. Done: committed as `168b967` "Add an architecture overview page with imagen diagrams" on `new_features`, and included in PR #1 (step 11).

## Corrections

None to the guide. The two 404 endpoints and the orphan `Backlog.vue` explain why step 3 lists a Backlog page that the app does not show.

---

Previous: [[Step 4: CLAUDE.md|Step-04-CLAUDE-md]] · Next: [[Step 6: Build a feature in Plan Mode|Step-06-Plan-Mode-Feature]]
