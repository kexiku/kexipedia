- To see the exact date the file was added to repo:

```bash
git log --diff-filter=A --follow --format=%ad --date=short -- README.md
```

- `--diff-filter=A` → show commits where the file was added
- `--follow` → follow the file across renames
- `--format=%ad` and `--date=short`→ format the output to display just the date
- `-- path/to/file` → only inspect that file
