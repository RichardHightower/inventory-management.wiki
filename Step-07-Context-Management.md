# Step 7: Context management

## Outline

1. Run `/context` to see what uses the context window.
2. Run `/compact`, with an instruction on what to keep.

## Instructions as given

After you build a feature, the context window can fill up. Check context usage:

```text
/context
```

`/context` shows how much context the conversation, the files, and the tools use. Compact the context:

```text
/compact
```

`/compact` summarizes the conversation, clears older context, and keeps the key information. Give `/compact` an instruction to choose what the summary keeps:

```text
/compact keep the details of the restocking feature
```

## What was done

Rick ran `/context` and `/compact` himself in his own Claude Code session (reported 9:58 a.m.). The step thread did not run them.

## Result

Done.

## Corrections

None to the commands. Note: the guide puts step 7 after a feature build, and its example names the restocking feature from Option A. If you choose Option B in step 6, change the `/compact` instruction to name the redesign.

---

Previous: [[Step 6: Build a feature in Plan Mode|Step-06-Plan-Mode-Feature]] · Next: [[Step 8: Add the Playwright MCP server|Step-08-Add-Playwright-MCP]]
