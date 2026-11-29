The `read` command is a [[Bash]] built-in utility that reads a single line of text from [[Standard streams|standard input]].

It splits the line into words based on the [[IFS]] variable and assigns those words to one or more variables.

## 📖 Usage

- Read from standard input (don't escape backslashes):

```bash
echo "What is your name?"
read -r name
echo "Hello, ${name}!"
```

- Display a prompt string:

```bash
read -rp 'Continue? [Y/n] ' ans 
```

- Enable silent mode (perfect for hiding sensitive data):

```bash
read -srp 'User password:' password
```

- Split input to multiple variables:

```bash
while IFS=$'\t' read -r id name email; do
  printf '%s: %s (%s)\n' "$id" "$name" "$email"
done
```





---

<small>Sources:</small>
<small>• https://linuxize.com/post/bash-read</small>
