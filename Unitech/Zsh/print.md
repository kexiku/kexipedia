`print` is a versatile [[Zsh]] builtin used to output text to the [[terminal]].

Compared to `echo`, `print` offers broader formatting options, such as prompt-style expansion (`-P`), column formatting (`-c`), filename pattern matching (`-m`) and many others.

It serves a similar purpose to the [[Bash]]'s [[Unitech/Bash/printf|printf]] command, but provides a more convenient and straightforward control over text values: `print` doesn't perform `printf`-style formatting by default, but rather treats its arguments as *literal strings*.

it doesn't need any format specifiers to be provided separately since all the formatting takes place in a single string argument.

## 🖨️ Usage

- Print the raw output:

```bash
print -r "\nice" # \nice
```

- Expand prompt escape codes:

```bash
print -P "%F{green}Apple%f" # Apple (🍏)
```

- Print to [[Standard streams|standard error]]:

```bash
print -u2 "Error: File not found"
```
