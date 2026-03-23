---
name: git-backdate-commits
description: Creates Git commits with custom author and committer dates while handling history rewrite risks safely.
---

# Git Backdate Commits

Use this skill when the user wants to create a Git commit with a past or custom date, or when they need to preserve a specific author and committer timestamp for a commit.

## When to use

Use this skill when:
- The user wants to create a new commit with a custom date
- The user wants to backdate a commit for migration, import, or archival purposes
- The user explicitly asks to set `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE`
- The user wants help rewriting commit dates in a controlled way

Do not use this skill when:
- The user is asking for normal commits with the current date
- The task would require rewriting published history without explicit approval
- The user has not clearly confirmed the intended date or scope of the rewrite

## Instructions

1. Confirm whether the user wants to:
   - create a new commit with a custom date, or
   - rewrite the date of an existing commit

2. Prefer the safest option first:
   - For a new commit, use `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` only for that commit
   - For existing commits, explain that changing old dates rewrites history and may require force-pushing

3. Before changing existing commit history:
   - warn clearly that commit hashes will change
   - ask for explicit confirmation if the branch may already be shared or pushed
   - avoid destructive commands unless the user explicitly approves them

4. When creating a backdated commit, use a command pattern equivalent to:
   - `GIT_AUTHOR_DATE="..." GIT_COMMITTER_DATE="..." git commit ...`

5. If the user provides a relative date such as "yesterday" or "last Monday", convert it into a clear absolute date before proceeding.

6. Preserve authorship intent:
   - do not change author identity unless the user asks for it
   - only change the dates requested by the user

7. After making the commit or rewrite:
   - show the resulting commit date
   - recommend verifying with `git log --pretty=fuller -1`

8. If a force push would be required, state that explicitly and do not perform it without approval.

## Commit message format

When creating a new commit, prefer Conventional Commits format.

If a dedicated commit-formatting or `git-commit` skill is available in the environment, use that skill to generate or normalize the commit message instead of duplicating that logic here.

Use patterns such as:
- `feat: add custom backdated commit support`
- `fix: correct author date handling`
- `chore: adjust commit timestamp workflow`

If the user already provided a commit message, preserve their intent but normalize it to Conventional Commits format when reasonable.

Avoid vague messages such as:
- `update stuff`
- `changes`
- `fixes`

## Safety rules

- Never rewrite published history without the user's explicit confirmation
- Never use `git push --force` or `git push --force-with-lease` without approval
- Never assume a date if the user's request is ambiguous
- Prefer reversible and minimal changes
