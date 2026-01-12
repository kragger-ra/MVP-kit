---
description: Commit changes with conventional message
---

Commit current changes.

Message format (Conventional Commits):
- feat: new feature
- fix: bug fix
- refactor: code change without feature/fix
- docs: documentation
- test: adding tests
- chore: maintenance

If $ARGUMENTS provided, use as message.
Otherwise, generate from changes.

Steps:
1. git add -A
2. git status (show what's being committed)
3. git commit -m "[type]: [description]"

Do NOT push.
