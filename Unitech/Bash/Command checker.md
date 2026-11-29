To check if a command exists:

```bash
command -v <command> &>/dev/null
```

> [!tip]
> In modern scripting, it's preferable to use `command -v` instead of `which`:
> - It's a shell builtin 
> - It complies with the [[POSIX]] standard
