`BASH_SOURCE` is an internal array variable in [[Bash]] that contains the source filenames corresponding to the elements in the execution call stack.

Unlike the [[Zero|$0]] variable, which always points to the initial [[Processes|process]] name, `${BASH_SOURCE[0]}` evaluates to the path of the currently executed script, regardless of whether the file was run directly or [[Source|sourced]].

For example, the [[Zero|$0]] variable in a sourced `script.sh` file will contain the current [[shell]] executable name (e.g. `/bin/bash`), while the value of `${BASH_SOURCE[0]}` will match the exact script name (`script.sh`).

> [!warning]
> `BASH_SOURCE` cannot resolve [[Symbolic links|symlinks]]: the `${BASH_SOURCE[0]}` value will point to the symlink's path, not the path of the target script file.

