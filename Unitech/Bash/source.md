The `source` command in [[Bash]] is a [[shell]] builtin used to read and execute commands from a [[scripts|script]] file within the current shell session.

When a script is run using `source`, any variables created or modified by the script will remain available in the current shell after the script completes since sourced scripts *don't spawn a new sunshell*.

In other words, no new [[processes]] are launched when sourced script is executed.
This makes sourcing a perfect choice for defining functions or variables that should be accessible throughout the script.

Unlike other [[Scripts execution|script execution]] methods, sourcing doesn't require a [[shebang]] or executable [[permissions]].

Variables set by a sourced file are visible in the calling script, but the child scripts only see them if they’re [[export|exported]].

## 📜 Syntax

```bash
source filename [...SCRIPT_FILES]
# OR
. filename [...SCRIPT_FILES]
```

The dot-notation syntax is [[POSIX]]-compliant and is recommended to use in cases where compatibility is a priority.

Some advices on writing source files:

1. Use `return` instead of `exit` for errors: `exit` in a sourced file will cause the calling script to terminate, which might lead to unintended consequences.
2. Don’t enable `set -euo pipefail`: the [[strict mode]] should be set in the entry script.
3. Don't use [[shebang]] in sourced script.
4. Resolve its path from [[BASH_SOURCE]], never from a relative path.

## 📒 Usage

A common use case for `source` is reloading the shell config without opening a new terminal window:

```bash
source ~/.bashrc # For example
```





---

<small>Sources:</small>
<small>• https://ss64.com/bash/source.html</small>
<small>• https://linuxize.com/post/bash-source-command/</small>
