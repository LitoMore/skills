---
name: git-commit-message
description: Use whenever the agent writes or revises a Git commit message, including when creating or amending a commit as part of a larger task. Match the repository's established style.
---

# Write a Git commit message

Identify the change the message will describe. Use the diff or scope the user supplied. For a working tree, check `git status --short` and read `git diff --cached` when changes are staged. If the index is empty, inspect the relevant unstaged changes and new files. Keep unrelated edits out of the summary.

Honor a format the user explicitly requests. Otherwise, check the project's contribution guidance for commit-message rules and read recent subjects with `git log -30 --no-merges --format=%s`. Use the written rules where they apply. If the history mixes styles, give more weight to recent commits for similar changes or the same component. Use `git log --no-merges --format=%s -- <path>` to narrow the sample when helpful. Treat release automation and bot updates as examples only when drafting a comparable commit.

Prefer subjects that tell the reader what changed. Use those as models for language, capitalization, verb form, prefixes, and punctuation. If even the most common subjects could describe almost any change, keep useful style conventions and supply the specifics from the diff or the user's description. For example, a history of `update code` can guide the use of lowercase, while a change that raises the retry limit to five warrants `raise retry limit to 5`.

Use Conventional Commits when the request or project evidence supports them. If there is no discernible convention, use a concise, descriptive subject.

Aim for a subject line of 50 characters or fewer. Prefer clarity over strict adherence to the limit. Move supporting details to the body when appropriate.

Include a body when the user asks for one or the project expects one. Otherwise, add a body when a concise subject would leave out distinct changes or useful context, such as why the change was needed. Separate the subject and body with a blank line.

- For several distinct changes, use a Markdown list. Start each item on its own line with a hyphen (`-`) and a space. Keep adjacent items together with no blank lines between them.
- To expand on a single point in the subject, write the explanation as a plain paragraph.

In both the subject and body, wrap code identifiers and other literal references in backticks. These include function and method names, variables, types, properties, file paths, commands, flags, configuration keys, environment variables, package and module names, skill names, and literal values. Leave general technical terms and product names unquoted in ordinary prose. For example, use React for the framework and `react` for the package.

Let the viewer wrap text to fit its width. Insert line breaks only where the content calls for them, such as between paragraphs or list items.

Never add agents as co-authors, including through automatically generated `Co-authored-by` trailers.

When committing as part of the task, use the resulting message for that commit. When the user asks only for wording, return one copy-ready message by default.
