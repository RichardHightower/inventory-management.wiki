# Make It Yours: Design docs v2

**Pull request:** [#9](https://github.com/RichardHightower/inventory-management/pull/9)

## Outline

1. Read the @claude review comments on PR #1.
2. Regenerate the stale diagrams and add new ones with imagen.
3. Judge every figure for labels and edges, then open a PR.

## Screenshots

![Hero image for the design overview](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/hero_imagen.png)
*Hero image for the design overview*

![The app at a glance](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/app-at-a-glance_imagen.png)
*The app at a glance*

![System architecture](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/architecture_imagen.png)
*System architecture*

![Restocking sequence](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/restocking_imagen.png)
*Restocking sequence*

![The greedy restock algorithm](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/restock-algorithm_imagen.png)
*The greedy restock algorithm*

![Data model](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/data-model_imagen.png)
*Data model*

![Views and the endpoints they call](https://raw.githubusercontent.com/RichardHightower/inventory-management/main/docs/diagrams/endpoints_imagen.png)
*Views and the endpoints they call*

## Instructions as given

Rick (10:34 a.m.): "read the comments for https://github.com/RichardHightower/inventory-management/pull/1 and create a new version of hte docs that use imagen and imagen-diagrams and inforgraphics to create compelling graphics for the design doc as a new PR in a new worktree."

## What was done

The step thread built the redo in worktree `.claude/worktrees/docs-v2` on branch `docs/design-docs-v2`, based on `new_features`. Commit `82815ff`.

## Result (10:42 a.m.)

PR #9 is open: https://github.com/RichardHightower/inventory-management/pull/9, into `new_features`.
- `@claude` itself pushed `0f32971` to PR #1 with the text fixes from its own review. It could not run imagen.
- PR #9 regenerates the architecture, endpoints, and tech stack images.
- New figures: a hero image, an app-at-a-glance infographic, the restocking sequence, the restock algorithm, and the data model.
- All figures passed `judge.py` and a vision check.

## Corrections

Pending. Input from the PR #1 comments (logged under step 11): the `@claude` reply at 10:21 a.m. lists what the step 5 docs get wrong after the Restocking commit:
1. Add Restocking to the views table, the endpoints diagram, and the architecture diagram's view list.
2. Reword "read-only" and "no write endpoints". `POST /api/restock-orders` exists, with in-memory state.
3. Add a "Restocking flow" section: budget slider, `GET /api/restock/recommendations`, Place Order, `POST /api/restock-orders`, server-side recompute, lead time of the slowest item, `RST-0001` ID scheme.
4. Document the new `unit_cost` and `lead_time_days` fields in `demand_forecasts.json`.
5. Add `restock-orders` to the Orders row.
6. Regenerate the architecture, endpoints, and tech stack images.

The redo branches from `new_features` or from PR #1's head, because the step 5 docs (`168b967`) are only on that branch.

---

Previous: [[Make It Yours: Tauri desktop app|Make-It-Yours-Desktop-App]]
