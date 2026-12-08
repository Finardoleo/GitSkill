---
name: code-review
description: Use when asked to review a branch before a pull request.
---

1. Run `git diff main...HEAD`.
2. Look for bugs, unhandled edge cases, missing tests and secrets.
3. Report by severity, with file and line.
4. Separate real problems from style suggestions.
5. Do not edit code unless asked.