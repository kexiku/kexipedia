Change file permission modes.

## 🔏 Usage

```bash
chmod <who>=<permissions> <file>

# Where `who` means who is being given the permission: user (u), group (g), others (o), or all the above (a)
```

You can add or subtract permissions from an existing set using `+` or `-`:

```bash
chmod u+x file.txt # Add execution rights to the user
```

`chmod` can also set permissions using *octal system*:

```bash
chmod xxx <file>
```

Where `xxx` is a 3-digit number where each digit can be anything from 0 to 7. The first digit applies to permissions for owner, the second digit applies to permissions for group, and the third digit applies to permissions for all others.





---

<small>Sources:</small>
<small>• https://www.geeksforgeeks.org/linux-unix/set-file-permissions-linux</small>
