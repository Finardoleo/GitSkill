---
name: split-commits
description: Use when there are many unrelated changes to commit.
---

1. Run `git status` and `git diff HEAD`, and read new untracked files.
2. Propose groups of files, each with a commit message.
3. Wait for approval.
4. For each group, stage only its files and commit. Check
   `git diff --staged` first.
5. If one file mixes two topics, ask the user how to handle it.
6. Commit only after approval. Never add a `Co-authored-by` trailer unless asked. Do not push.