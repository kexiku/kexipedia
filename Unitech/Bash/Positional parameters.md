*Positional parameters*, also called *positional arguments*, are numbered variables in [[Bash]] that store the arguments given to script or function.

## 🔖 Common parameters

- `$0`: The name or path of the executed script
- `$1`: The first argument
- `$2`: The second argument
- ...
- `${10}`: The tenth argument (*require curly braces*)

- `$#`: The total count of arguments (*exclude `$0`*)
- `$@`: All arguments separated by spaces

## 📍 Usage

```bash
./script.sh arg1 arg2 arg3
```

In this example:

- `$0` contains the script name (`./script.sh`)
- `$1` contains the first argument (`arg1`)
- `$2` contains the second argument (`arg2`)
- `$3` contains the third argument (`arg3`)
- `$#` contains the number of arguments (`3`)

You can [[Parameter expansion|set default values]] for parameters if they are not provided:

```bash
NAME="${1:-Alice}"
GREETING="${2:-Hello}"

echo "$GREETING, $NAME!"
```





---

<small>Sources:</small>
<small>• https://bash.cyberciti.biz/guide/$1</small>
<small>• https://linuxize.com/post/bash-positional-parameters</small>
