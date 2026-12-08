---
name: commit-changes
description: Use when asked to commit changes or write a commit message.
---

1. Run `git diff --staged`. If nothing is staged, there is nothing to commit.
2. Write a message in Conventional Commits format: `type(scope): summary`. Types: summary`.
   Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
3. Keep the summary under 50 characters if posible, in the imperative mood.
4. Add a body only if the reason for the change isn't obvious.
5. Add co-author only if prompted to by the user. 
6. Show the message and wait for approval before committing.