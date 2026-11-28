The `realpath` command in [[Linux]] converts each filename argument to an absolute pathname.

It can be treat as a modern, feature-rich alternative to [[readlink]] command.

By default, `realpath` expands all [[symbolic links]] and resolves redundant path elements like `.` and `..`.

## 📁 Usage

- Get the file path:

```bash
realpath file.txt # → /home/user/file.txt
```





---

<small>Sources:</small>
<small>• https://man7.org/linux/man-pages/man3/realpath.3.html</small>
