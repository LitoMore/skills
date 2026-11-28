# LitoMore Personal Skills

My collection of reusable agent skills.

## Adding a skill

Create a directory under `skills/` using a lowercase, hyphen-separated name. For example, a skill named `review-notes` would start with `skills/review-notes/SKILL.md`:

```markdown
---
name: review-notes
description: Review meeting notes when the user wants a summary of decisions and action items.
---

Summarize the decisions, then list each action item with its owner and due date when available.
```

Keep any scripts, references, or assets the skill needs in its directory.

## License

MIT
