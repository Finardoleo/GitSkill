---
name: conflict-resolver
description: Use when a merge or rebase has conflicts.
---

1. Run `git status` to find conflicted files and whether this is a merge or
   a rebase ("ours" and "theirs" are swapped during a rebase).
2. Explain what each side was trying to do.
3. Propose a resolution and wait for approval.
4. After editing, remove all conflict markers and run the tests.
5. Stage the resolved files. Ask before continuing the merge or rebase.