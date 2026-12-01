# Step 1: Fork and clone

## Outline

1. Fork beck-source/inventory-management to your account.
2. Clone the fork and create the `new_features` branch.
3. Check the remotes: `origin` is the fork, `upstream` is beck-source.

## Instructions as given

Fork https://github.com/beck-source/inventory-management to your GitHub account (Option 1, recommended). Then:

```bash
git clone git@github.com:YOUR_USERNAME/inventory-management.git
cd inventory-management && git checkout -b new_features
```

Option 2 downloads the ZIP and runs `git init && git add -A && git commit -m "initial commit"` then `git checkout -b new_features`. Option 2 skips the fork, so later GitHub steps do not work.

Rick added: put the clone under `/Users/richardhightower/clients/spillwave/src/partner_base_camp`.

## What was done

1. Claude created the `partner_base_camp` folder, because it did not exist.
2. Claude ran `gh repo fork --clone` for the upstream repo into that folder.
3. Claude created and checked out the `new_features` branch.

## Result

- Fork: https://github.com/RichardHightower/inventory-management
- Clone: `.../partner_base_camp/inventory-management`
- Remotes: `origin` is the fork. `upstream` is beck-source.
- Branch: `new_features`

## Corrections

None to the guide. `gh repo fork --clone` does the fork and the clone in one command.

---

Next: [[Step 2: Launch Claude Code and pick a model|Step-02-Launch-Claude-Code]]
