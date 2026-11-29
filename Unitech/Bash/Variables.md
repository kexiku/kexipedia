## ↔️ Variables expansion

There are 3 ways to expand a variable in Bash:

- `$var`: Expand a variable
- `"$var"`: Expand a variable preserving its value as a single argument
- `"${var}"`: Expand a variable with explicit boundaries around the variable name

The third way also allows to use [[parameter expansion]] features, such as setting the default value or cutting the string.

> [!warning]
> Wrapping a string in single quotes prevents variables from expanding by treating characters literally:
> 
> ```bash
> name="Alice"
> echo 'Hello, ${name}!' # Output: "Hello, ${name}!"
> ```
> 
> To ensure all variables are expanded correctly, always enclose the corresponding string in double quotes (`""`)
