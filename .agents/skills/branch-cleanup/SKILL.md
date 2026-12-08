---
name: branch-cleanup
description: Use when the user wants to delete old or merged branches.
---

1. Run `git branch --merged main`.
2. Exclude `main`, `master`, `develop` and the current branch.
3. List the rest and ask which to delete.
4. Use `git branch -d`, never `-D`. Do not delete remote branches.