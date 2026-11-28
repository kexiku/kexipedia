[[Bash]] supports two types of arrays:

1. *numerically indexed arrays* (use integers as keys)
2. *associative arrays* (use strings as keys)

In indexed arrays, counting always starts at zero.

> [!info]
> Unlike most programming languages, Bash array elements do not have to be the same data type: thus, an array can contain both strings and numbers

## 🗃️ Usage

- Create an indexed array:

```bash
declare -a array
```

- You can declare an indexed array with elements at once: 

```bash
array=( element_1 element_2 element_3 )
```

- Create an associative array:

```bash
declare -A assoc
```

- Access an element:

```bash
${array[index]} # Indexed array
${array[key]} # Associative array
```

> [!tip]
> Indexed arrays can be accessed from the end using negative indices:
> ```bash
> ${array[-1]} # Returns the last element
> ```

- Access all elements:

```bash
${array[@]} # Expand each element as a separate word
${array[*]} # Expands to a single string with elements separated by spaces
```

- Get the array lenght:

```bash
${#array[@]}
```

- Loop through an array:

```bash
declare -a array=( "Alpha" "Beta" "Gamma" )

# Print both keys and values
for i in "${!array[@]}"
do
  echo "$i" "${array[$i]}"
done
```

- Add an element at a specific index:

```bash
array[index]="New Element"
```

- Append one or more elements without specifying an index:

```bash
array+=( "New Element" )
```

To extract a portion of an array:

```bash
${array[@]:offset:length}
```

- `offset` - the starting index
- `length` - the number of elements to return





---

<small>Sources:</small>
<small>• https://linuxize.com/post/bash-arrays</small>
