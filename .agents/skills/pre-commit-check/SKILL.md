---
name: pre-commit-check
description: Use before committing, or when asked to check staged changes.
---

1. Run `git diff --staged --stat`, then `git diff --staged`.
2. Look for:
   - API keys, passwords, tokens or `.env` files
   - leftover debug prints or breakpoints
   - merge conflict markers
   - large or generated files
3. Report each problem with file and line, masking any secret values.
4. Exclude flagged files from the commit:
   - Unstage each one with `git restore --staged <file>`. Never delete it
     or discard its changes.
   - If it should never be tracked (such as `.env`), suggest adding it to
     `.gitignore`.
   - If the problem is only a few lines in a needed file, ask the user how
     to fix it.
   - Tell the user what was excluded and why. Do not commit or push without
     permission.
5. Before any push, check the outgoing commits with
   `git log -p @{u}..HEAD`. If a flagged file or secret is already in one,
   stop and warn the user. Do not push or rewrite history on your own.