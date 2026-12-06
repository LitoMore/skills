---
name: write-pr-description
description: Write or revise the description of a pull request, including when opening a PR as part of a larger task.
---

# Write a pull request description

Read the diff against the target branch and use the context the author supplied. Write as you would to a teammate reviewing the change. Lead with the behavior that changed or the problem it solves. Explain a design choice when its reason would be hard to infer from the patch.

For a small change, a sentence or two is often enough. Use plain paragraphs by default. For a more involved change, add a list or a descriptive heading only when it helps the reviewer find a distinct point. Honor any format the user requests or the repository requires.

Leave routine test commands and passing CI results out of the description. Skip the stock Validation section. Mention verification when it gives the reviewer information they can act on, such as a device-specific issue that still needs a manual check.
