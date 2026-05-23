---
description: Generate a conventional commit message for staged changes. Use when user asks to commit or wants a commit message.
---

Look at the staged git changes using `git diff --staged`.

Generate a commit message following Conventional Commits format:
- feat: new feature
- fix: bug fix
- refactor: code restructuring
- docs: documentation changes
- style: formatting, no code change
- test: adding tests
- chore: maintenance tasks

Format: `type(scope): brief description`

Example: `feat(auth): add refresh token rotation`

Show the message and ask for confirmation before committing.
