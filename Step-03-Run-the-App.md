# Step 3: Install dependencies and run the servers

## Outline

1. Install the backend with `uv sync` and the frontend with `npm install`.
2. Start the backend on port 8001 and the frontend on port 3000.
3. Open the app and the API docs, and click through the pages.

## Screenshots

![The Overview page on http://localhost:3000 after step 3](https://raw.githubusercontent.com/wiki/RichardHightower/inventory-management/images/overview.png)
*The Overview page on http://localhost:3000 after step 3*

## Instructions as given

Paste this prompt:

```text
Install dependencies and start the development servers and open up the frontend and backend in my respective browser windows.
```

Claude installs the frontend deps (`cd client && npm install`) and the backend deps (`cd server && uv sync`). Claude starts the backend on port 8001 and the frontend on port 3000. Open http://localhost:3000 and click through the pages. The app has planted bugs to fix later.

## What was done

1. `uv sync` in `server/`.
2. `npm install` in `client/` (0 vulnerabilities).
3. Started the backend on 8001 and the frontend on 3000, both in the background of the session.
4. Opened http://localhost:3000 and http://localhost:8001/docs in the Claude app browser pane (not Chrome).

## Result

Both servers returned HTTP 200. The dashboard loads with its KPI cards.

## Corrections

The page names differ from the guide. See errata row 7.

---

Previous: [[Step 2: Launch Claude Code and pick a model|Step-02-Launch-Claude-Code]] · Next: [[Step 4: CLAUDE.md|Step-04-CLAUDE-md]]
