*Conditional expressions* in [[Bash]] are used in [[conditional statements]] to test file attributes and evaluate conditions, returning an [[exit status]] of `0` for true and a non-zero exit status for false.

## 📄 File checks

```bash
[[ -f ${file} ]] # File exists
[[ -d ${file} ]] # Directory exists
[[ -e ${file} ]] # File/Directory exists

[[ -L ${file} ]] # Symlink exists

[[ -s ${file} ]] # File not empty
```

## 🔐 Permission checks

```bash
[[ -r ${file} ]] # File is readable
[[ -w ${file} ]] # File is writeable
[[ -x ${file} ]] # File is executable
```

## 📝 String checks

```bash
[[ -z ${string} ]] # String is empty (length is zero)
[[ -n ${string} ]] # String is not empty
```

> [!warning]
> While `-a` and `-e` are equivalent in Bash, it's strongly recommended to always use `-e` instead of `-a` to check the file's existence.
> 
> The `-a` option has been deprecated and can cause syntax confusion, as it also serves as the logical "AND" operator inside single brackets (`[ ... ]`).
> 
> `-e` complies with [[POSIX]] standards as well, making your scripts significantly more portable across different shells.





---

<small>Sources:</small>
<small>• https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html</small>
<small>• https://github.com/bobbyiliev/introduction-to-bash-scripting</small>
