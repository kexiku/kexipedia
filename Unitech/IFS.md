*IFS* (stands for *Internal Field Separator*) is a special [[Bash]] environment variable that determines how strings are split into individual words during text processing.

By default, Bash sets `IFS` to include three whitespaces:

- Space (`' '`)
- Tab (`\t`)
- Newline (`\n`)

You can change the `IFS` value if you need to parse strings with non-standard delimiters, such as comma (`,`) or dash (`-`):

```bash
IFS=","
```

Or, you can re-assign it by excluding some strings from it:

```bash
IFS=$' \t' # Exclude new lines
```

> [!tip]
> To avoid breaking subsequent commands that rely on whitespace separation, it is standard practice to save the original `IFS` value before changing it globally:
> ```bash
> # Save old IFS
> OLD_IFS=$IFS
> # Set custom IFS
> IFS=":"
> # ... run your code ...
> # Restore default IFS
> IFS=$OLD_IFS
> ```