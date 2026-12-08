---
name: new-skill-commit
description: Use when asked to commit a new skill.
---

1. Run `git status` to find the changed skill folder. If there are several,
   ask which one. If there are none, say so and stop.
2. Check its `SKILL.md`:
   - frontmatter has `name` and `description`
   - `name` matches the folder name
   - `description` says when to use the skill
   - referenced files exist
   - no secrets or personal paths
3. Report any problems and wait for the user to decide.
4. Stage only that folder with `git add <folder>`. If other files were
   already staged, stop and ask.
5. Propose a message: `feat(skills): add <name> skill` for a new skill.
   For an update, use `fix` or `docs` as appropriate, and describe the change.
6. Commit only after approval. Never add a `Co-authored-by` trailer unless
   asked. Do not push.