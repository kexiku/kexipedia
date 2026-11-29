Create a temporary file or directory.
## ♻️ Usage

By default, running `mktemp` without arguments creates an empty file in `/tmp` (or `$TMPDIR` if set):

```bash
mktemp # Output: /tmp/tmp.8aB3x9KqLp
```

- Create a temporary directory:

```bash
mktemp -d # Output: /tmp/tmp.9zW2m4NvRt
```

Use a custom naming template:

```bash
mktemp /tmp/myapp.XXXXXX # Output: /tmp/myapp.4fG8hJ
```

Template should be in format `filename.XXX`, when `X` characters are placeholders that `mktemp` replaces with random characters.

> [!warning]
> At least 3 consecutive `X`'s are required at the end of the template string





---

<small>Sources:</small>
<small>• https://man7.org/linux/man-pages/man1/mktemp.1.html</small>
