# Step 8: Add the Playwright MCP server

## Outline

1. Check `.mcp.json` first: the repo already pins Playwright.
2. Run `claude mcp add playwright npx @playwright/mcp@latest` only if you need it.

## Instructions as given

MCP servers connect Claude to external tools, such as browser automation, database access, or API integrations. See https://code.claude.com/docs/en/mcp. Press `!` to enter Bash mode, then run:

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

The Playwright MCP server lets Claude control a browser.

## What was done

The step thread checked the command against the repo config (10:06 a.m. report).

## Result

Done. The handout command creates a second, unpinned local `playwright` entry next to the pinned project entry in `.mcp.json`.

## Corrections

Errata row 11 is confirmed. The repo `.mcp.json` already defines a `playwright` server, pinned to `@playwright/mcp@0.0.37`, plus a `github` server. `claude mcp add` with no `--scope` writes a local-scope server with the same name. Local scope wins over project scope, so the `@latest` version replaces the pinned one for you only. The repo also has `.claude/mcp-config.json` with the same two servers. The workshop does not use that file.

---

Previous: [[Step 7: Context management|Step-07-Context-Management]] · Next: [[Step 9: Use the Playwright MCP to test the app|Step-09-Test-with-Playwright]]
