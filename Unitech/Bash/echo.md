The `echo` command is a [[Bash]] builtin that writes text strings to [[Standard streams|standard output]].

It's commonly used in [[shell]] scripts to display messages or command execution results to user's terminal.

> [!info]
> There is also a standalone `/usr/bin/echo` utility in [[Linux]], but the shell builtin version takes precedence.

## 🪞 Usage

- Display text:

```bash
echo "Hello, world!"
```

- Display text with shell variables:

```bash
echo "Current user: $USER"
```

- Interpret backslash escape sequences:

```bash
echo -e "Menu:\n"
```

- Do not output a trailing newline:

```bash
echo -n "There's no new lines here"
```

- [[Redirection|Redirect]] output to a file:

```bash
echo "some text" >> ~/file.txt
```

- Send output to [[Standard streams|standard error]]:

```bash
echo "Error: something went wrong" >&2
```





---

<small>Sources:</small>
<small>• https://linuxize.com/post/echo-command-in-linux-with-examples</small>
