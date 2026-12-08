---
name: daily-summary
description: Use when asked what was done today or needs a standup update.
---

1. Get the author with `git config user.email`.
2. Run `git log --all --since=midnight --author="<email>" --stat`.
3. Summarize by topic in a few bullets, not commit by commit.
4. If there are no commits, say so. Do not invent activity.