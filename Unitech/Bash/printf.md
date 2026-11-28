The `printf` command in [[Bash]] is a powerful [[shell]] builtin used to format and print text.

It supports a variety of escape characters and format specifiers, such as newline (`\n`), tab (`\t`), floating-point numbers and many others.

`printf` serves as a more reliable and feature-rich alternative to `echo`, mirroring the behavior of the C language's `printf()` function.

## 🖨️ Usage

- Print a literal string:

```bash
printf "Hello, %s!" "Alice" # Hello, Alice!
```

> [!info]
> Unlike `echo`, `printf` doesn't automatically append a trailing newline to the string.
> 
> To add a newline, you must use the escape sequence:
> 
> ```
> printf "%s\n" "Done"
> ```

- Print a decimal integer:

```bash
printf "%d" 42
```

- Print a literal percentage sign:

```bash
printf "Disk usage: %d%%" 75 # Disk usage: 75%
```

- Print a floating-point number:

```bash
printf "Pi is approximately %f" 3.14159 # Pi is approximately 3.141590
```

- Assign the output to variable:

```bash
printf -v message "Some %s" "output"
```





---

<small>Sources:</small>
<small>• https://linuxize.com/post/bash-printf-command</small>
