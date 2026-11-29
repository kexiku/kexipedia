`mapfile` is a [[Bash]] built-in command that reads lines from standard input directly into an indexed [[Unitech/Bash/Arrays|array]] variable.

## 🗺️ Usage

- Read a file into an array:

```bash
mapfile -t arr < file.txt # Strip the trailing newline
```

- Read command output into an array using [[process substitution]]:

```bash
mapfile -t arr < <(jq -r '.users[]' "data.json")
```





---

<small>Sources:</small>
<small>• https://www.geeksforgeeks.org/linux-unix/mapfile-command-in-linux-with-examples</small>
