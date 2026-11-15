The `shift` command is a [[Bash]] builtin that removes the first [[Positional parameters|positional parameter]] and moves all other ones to the left:

- `$2` becomes `$1`
- `$3` becomes `$2`
- And so on

It's useful for argument iterations when multiple "option"-"value" pairs need to be processed.

## 🛹 Usage

The `shift` command is useful for processing arguments one at a time:

```bash
while [ $# -gt 0 ]; do
    echo "Processing: $1"
    shift
done
```

You can also use `shift` to move multiple parameters at a time:

```bash
shift 3 # Move all arguments 3 positions to the left
```





---

<small>Sources:</small>
<small>• https://www.geeksforgeeks.org/linux-unix/shift-command-in-linux-with-examples</small>
<small>• https://linuxize.com/post/bash-positional-parameters</small>
