*Process substitution* is a powerful [[Bash]] feature that allows the [[Standard streams|output]] of a command to be treated as a file.

It creates a temporary file descriptor (typically under `/dev/fd/`) that contains the output of a running command.

Process substitution is particularly handy when a command expects files as arguments, but you want to pass the output of other commands to it.

There are two forms of process substitution:

- `<(command)`: Read the command's output
- `>(command)`: Write to the command's input

## ⚗️ Usage

- The most common use case is comparing outputs from different commands:

```bash
# Compare sorted vs unsorted file
diff <(sort data.txt) <(cat data.txt)
```

- Using [[tee]], you can send output to multiple destinations simultaneously:

```bash
echo "Log entry: $(date)" | tee >(cat >> logfile.txt) >(logger -t myapp)
```





---

<small>Sources:</small>
<small>• https://oneuptime.com/blog/post/2026-01-24-bash-process-substitution/view</small>
