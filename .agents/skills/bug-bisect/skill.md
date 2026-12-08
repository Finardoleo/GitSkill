---
name: bug-bisect
description: Use when asked to find which commit introduced a bug.
---

1. Require a clean working tree.
2. Ask for a known good commit and a way to test for the bug.
3. Run `git bisect start`, `git bisect bad`, `git bisect good <hash>`.
4. Test each step and mark it `good` or `bad`.
5. Report the culprit commit, then always run `git bisect reset`.