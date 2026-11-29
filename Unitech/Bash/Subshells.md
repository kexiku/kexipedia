A *subshell* in [[Bash]] is a separate child [[Processes|process]] spawned by the parent [[shell]] to execute commands in an isolated environment.

Because it runs in its own isolated space, any changes made inside a subshell (such as modifying variables or changing directories) disappear once the subshell finishes and never affect the parent shell.

## 🐚 Usage

- Run a command in the subshell:

```bash
(cd /some/other/directory)
pwd # Prints the script's directory
```

> [!info]
> [[Command substitution]] and [[process substitution]] create subshells as well
