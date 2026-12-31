# Contributor settings

Inspect existing and nested `.editorconfig` and `.gitattributes` files, formatter and linter settings, and representative tracked source files in each relevant language or package. Exclude generated and vendored code from style decisions.

## Match the project

Preserve established indentation, including the width of spaces. Use file-specific rules when conventions differ. Recommend tabs for unconstrained source files only when there is no established style and the language permits them. Check actual XO or Prettier settings and formatted files before assuming a default.

For example, a TypeScript project using tabs with a two-column width and two-space JSON and YAML could start with this [EditorConfig](https://spec.editorconfig.org/).

```ini
root = true

[*]
end_of_line = lf
insert_final_newline = true

[*.ts]
indent_style = tab
indent_size = 2

[*.{json,yml,yaml}]
indent_style = space
indent_size = 2
```

Use `root = true` at the intended configuration boundary. Merge only missing or conflicting rules within scope. Keep intentional exceptions such as Markdown hard breaks and byte-sensitive fixtures.

## Align Git and editors

Follow the repository's line-ending conventions regardless of the local checkout. When no convention exists, recommend LF across platforms and pair `end_of_line = lf` with this [Git attributes](https://git-scm.com/docs/gitattributes) default.

```gitattributes
* text=auto eol=lf
```

Preserve binary exclusions, Git LFS filters and file-specific line endings. Mirror checkout exceptions in EditorConfig where applicable.

Check representative paths with `git ls-files --eol` and an EditorConfig resolver when available. Review the diff and leave bulk normalization for an explicit migration request.
