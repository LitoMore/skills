---
name: git-commit-message
description: Use whenever the agent writes or revises a Git commit message, including when creating or amending a commit as part of a larger task. Match the repository's established style.
---

# Write a Git commit message

Identify the change the message will describe. Use the diff or scope the user supplied. For a working tree, check `git status --short` and read `git diff --cached` when changes are staged. If the index is empty, inspect the relevant unstaged changes and new files. Keep unrelated edits out of the summary.

Honor a format the user explicitly requests. Otherwise, check the project's contribution guidance for commit-message rules and read recent subjects with `git log -30 --no-merges --format=%s`. Use the written rules where they apply. If the history mixes styles, give more weight to recent commits for similar changes or the same component. Use `git log --no-merges --format=%s -- <path>` to narrow the sample when helpful. Treat release automation and bot updates as examples only when drafting a comparable commit.

Match the language, capitalization, verb form, prefixes, and punctuation of the relevant subjects. For example, a history of `Add search` and `Fix keyboard navigation` suggests `Add dark mode`. A history of `feat(ui): add search` and `fix(ui): handle arrow keys` suggests `feat(ui): add dark mode` for the same UI feature. Use Conventional Commits when the request or project evidence supports them. If there is no discernible convention, use a concise, descriptive subject.

When committing as part of the task, use the resulting message for that commit. When the user asks only for wording, return one copy-ready message by default. Include a body when the user asks for one or the project expects one.
