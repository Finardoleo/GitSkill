---
name: sync-branch
description: Use when asked to update their branch with main.
---

1. Run `git status`. If there are uncommitted changes, stop and ask.
2. Run `git fetch origin`.
3. After approval, run `git merge origin/main`.
4. If there are conflicts, list them and ask how to proceed.
5. Do not push.