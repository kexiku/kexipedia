Concatenate files and print on the [[Standard streams|standard output]].

## 🐈 Usage

- View the content of a single file:
`
```bash
cat file_name
```

> [!tip]
> To view a file content in reversed order, use the **`tac`** command

## 🐈‍⬛ Heredoc

The *heredoc* (short for "*here document*") is a handy way to pass multiline blocks of text directly into a command or a file without using multiple `echo` statements:

```bash
cat <<EOF
... some text ...
EOF
```





---

<small>Sources:</small>
<small>• https://www.geeksforgeeks.org/linux-unix/cat-command-in-linux-with-examples</small>
