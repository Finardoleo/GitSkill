# GitSkill

GitSkill is a collection of agent skills for common Git workflows and repository
tasks. 

## Skills

### Git workflow

- [branch-cleanup](.agents/skills/branch-cleanup/SKILL.md) — identify old or merged local branches for deletion.
- [bug-bisect](.agents/skills/bug-bisect/skill.md) — find which commit introduced a bug.
- [conflict-resolver](.agents/skills/conflict-resolver/SKILL.md) — resolve merge or rebase conflicts.
- [new-branch](.agents/skills/new-branch/SKILL.md) — start a new branch.
- [sync-branch](.agents/skills/sync-branch/SKILL.md) — update a branch with `main`.

### Changes and commits

- [commit-changes](.agents/skills/commit-changes/SKILL.md) — prepare and make an approved commit.
- [new-skill-commit](.agents/skills/new-skill-commit/SKILL.md) — validate and commit a new skill.
- [pre-commit-check](.agents/skills/pre-commit-check/SKILL.md) — inspect staged changes before committing.
- [split-commits](.agents/skills/split-commits/SKILL.md) — group unrelated changes into separate commits.

### Repository and general tasks

- [code-review](.agents/skills/code-review/SKILL.md) — review a branch before a pull request.
- [daily-summary](.agents/skills/daily-summary/SKILL.md) — summarize today's work.
- [gitignore-setup](.agents/skills/gitignore-setup/SKILL.md) — create or improve a `.gitignore`.
- [repo-status](.agents/skills/repo-status/SKILL.md) — explain the current repository status.
- [roll-dice](.agents/skills/roll-dice/SKILL.md) — roll a die with a requested number of sides.

## Using the skills

Ask your coding agent for one of these tasks in the repository. The skill files
contain the steps and safeguards for handling each request.
