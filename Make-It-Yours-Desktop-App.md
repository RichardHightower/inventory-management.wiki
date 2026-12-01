# Make It Yours: Tauri desktop app

**Pull request:** [#11](https://github.com/RichardHightower/inventory-management/pull/11)

## Outline

1. Study the motion project for the Tauri setup, the tests, and the MCP bridge.
2. Make the app icon with imagen.
3. Build the desktop app on the Vue client and the existing REST backend.
4. Add light and dark themes, then test with cargo, Playwright, and the Tauri MCP.

## Screenshots

![The app icon, made with imagen](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/icon-source/icon-1024.png)
*The app icon, made with imagen*

![Desktop app, light theme, Overview](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/screenshots/light-overview.png)
*Desktop app, light theme, Overview*

![Desktop app, dark theme, Overview](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/screenshots/dark-overview.png)
*Desktop app, dark theme, Overview*

![Desktop app, light theme, Restocking](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/screenshots/light-restocking.png)
*Desktop app, light theme, Restocking*

![Desktop app, dark theme, Restocking](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/screenshots/dark-restocking.png)
*Desktop app, dark theme, Restocking*

![Desktop app, dark theme, Reports](https://raw.githubusercontent.com/RichardHightower/inventory-management/feature/tauri-desktop/desktop/screenshots/dark-reports.png)
*Desktop app, dark theme, Reports*

## Instructions as given

Rick (10:32 a.m.): "for the make it our own section.. i would like a desktop version of htis app using tauri.. look at the spillwave solutions motion application and create a desktop version with a custom icon you create with imagen. it should be like the website but have a look and feel of a desktop app in dark mode or light mode check out hte motion oproject on how to set up tests and mcp for tauri, and do this in worktree and create a PR for it.. you should fully test the desktop app. it should use the web backend REST interface."

Requirements:
1. A Tauri desktop version of the inventory app.
2. Model the setup on the Spillwave motion project (`/Users/richardhightower/clients/spillwave/src/motion`), including its test setup and its Tauri MCP setup.
3. A custom app icon made with imagen.
4. The same features as the web app, with a desktop look and feel, in dark mode and light mode.
5. Use the existing FastAPI REST backend (port 8001). No new backend.
6. Full tests of the desktop app.
7. Its own worktree and its own PR on the fork.

## What was done (10:37 a.m.)

In progress in worktree `.claude/worktrees/desktop` on branch `feature/tauri-desktop`. The setup follows the motion project: an `mcp-bridge` cargo feature, a `tauri.mcp.conf.json`, and `@hypothesi/tauri-mcp-server@0.12.0`. The icon is made with imagen.

## Result (11:00 a.m.)

PR #11 is open: https://github.com/RichardHightower/inventory-management/pull/11, into `new_features`. Head commit `2a514e3`.
- Code: `client/src-tauri`. It follows the motion patterns: the `mcp-bridge` cargo feature, `tauri.mcp.conf.json`, and `@hypothesi/tauri-mcp-server@0.12.0`.
- Themes: CSS variables for System, Light, and Dark. A panel shows when the backend is down.
- Icon: made with imagen. `npx tauri icon` made the other sizes.
- Tests: `cargo test` 4 of 4 (also with `--features mcp-bridge`), Playwright 14 of 14 in both themes, `npm run verify` passes, `tauri build --debug` makes the `.app`, and the MCP bridge drove all 7 tabs in both themes.
- A third stale screenshot (dark Finance) was retaken (P28).
- Open items: `Cargo.lock` is ignored by `*.lock` (P31). The shots have no window buttons, because the terminal has no Screen Recording permission (P30). `desktop/BRIEF.md` and `desktop/mcp.json` are committed as the build brief. Remove them before merge if you do not want them in the repo.

## Corrections (10:45 a.m.)

With `bundle.targets` set to `"all"`, a macOS build also makes a DMG. The DMG script (`bundle_dmg.sh`) opens a Finder "drag to Applications" window on every build, and Rick saw these windows again and again. Fix: set `"targets": ["app"]` (or pass `--bundles app` or `--no-bundle`) for test builds, and use `tauri dev` while you iterate. The step thread changed this in the worktree and ejected the two mounted DMGs. One copy of the app remains at `/Applications/Catalyst Inventory.app`. Remove it when the step is done if you do not want it. Other notes:
- Related folders under `clients/spillwave/src/`: `motion`, `motion-pdf-tables`, and `motion-ui-wireframe`. The reference is `motion`.
- `client/src/api.js` has the hard-coded base URL `localhost:8001` (found in step 5). The desktop app needs that URL to work from the Tauri webview, and the FastAPI CORS settings must allow the Tauri origin (`tauri://localhost` or `http://tauri.localhost`).
- Tauri builds need a Rust toolchain on the Mac.

---

Previous: [[Expert challenge: Reports page bug bounty|Expert-Reports-Bug-Bounty]] · Next: [[Make It Yours: Design docs v2|Make-It-Yours-Design-Docs-v2]]
