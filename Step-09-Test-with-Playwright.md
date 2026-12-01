# Step 9: Use the Playwright MCP to test the app

## Outline

1. Restart Claude Code and check `/context` and `/mcp`.
2. Ask Claude to click through every tab and take screenshots.
3. Record the console errors that the test finds.

## Screenshots

![/mcp lists the project MCP servers](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/step9-mcp-list.png)
*/mcp lists the project MCP servers*

## Instructions as given

1. Restart Claude Code to load the MCP configuration: run `/exit`, then `claude`.
2. Run `/context`. MCP servers use some of the context budget for their tool definitions.
3. Run `/mcp` and check that `playwright` is in the list.
4. Paste this prompt:

```text
Use Playwright MCP to test the app:
1. Start the development servers
2. Navigate to localhost:3000
3. Take a screenshot of the dashboard
4. Click through the main navigation tabs and verify each page loads
```

Claude opens a browser, goes through the app, takes screenshots, and reports what it finds. Iterate on anything that looks wrong.

The guide says: "This repo already has Playwright configured in `.mcp.json`, but we teach the install process here so you know how to add MCP servers to your own projects."

## What was done

Rick restarted Claude Code and ran `/mcp` himself (screenshot at 10:01 a.m.). The step thread ran the test. Its session had no Playwright MCP loaded, so it used the Claude app built-in browser instead.

![Step 9 /mcp output](images/step9-mcp-list.png)

The `/mcp` screen shows:
- Project MCPs from `.mcp.json`: `github` (26 tools) and `playwright` (21 tools), both loaded.
- A warning: the `github` server is missing the environment variable `GITHUB_PERSONAL_ACCESS_TOKEN`.
- User MCPs from `~/.claude.json`: brave-rick, brave-search, context7, git, memory, notionApi, perplexity-ask, sequential-thinking.
- claude.ai connectors, such as Box, Claude Docs, Docusign (demo), and Gmail.
- 48 servers in total.

## Result

The `playwright` check passes in Rick's session. All 7 tabs load, including the new Restocking tab from the step 6 worktree. `App.vue` calls `GET /api/tasks` on every page, and the server returns 404 (the same missing route that step 5 found).

## Corrections

The screenshot lists `playwright` only under Project MCPs, with no local-scope entry visible. The step 8 `claude mcp add` result is not confirmed. Run `claude mcp list` or `claude mcp get playwright` to check which scope is active. Set `GITHUB_PERSONAL_ACCESS_TOKEN` before the GitHub steps, or the `github` server cannot authenticate. The top of the screenshot shows the `/context` summary line "MCP tools (loaded on demand)". This version of Claude Code defers MCP tool definitions, so 48 servers cost less context than the guide suggests. Step 9 confirms errata row 11. The repo already configures Playwright, so step 8 adds a second, local-scope copy. Confirmed: a remote session cannot restart itself to load a new MCP server. The step thread had no Playwright tools and fell back to the built-in browser.

---

Previous: [[Step 8: Add the Playwright MCP server|Step-08-Add-Playwright-MCP]] · Next: [[Step 10: Install the Claude GitHub App|Step-10-GitHub-App]]
