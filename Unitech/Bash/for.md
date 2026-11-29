The `for` loop in [[Bash]] iterates over a list of items and performs the given set of commands.

The basic Bash `for` loop syntax is:

```bash
for item in [LIST]
do
  [COMMANDS]
done
```

## 🔄 Usage

- Loop over strings:

```bash
for letter in Alpha Beta Gamma; do
  echo "$letter"
done
```

- Loop over a range of numbers:

```bash
for i in {1..10}; do
  echo "$i"
done
```

- Loop over [[Unitech/Bash/Arrays|array]] elements:

```bash
USERS=("Alice" "Bob" "Charlie")

for user in ${USERS[@]}; do
  echo "$user"
done
```

- Loop with initializing step (C-style loop):

```bash
for ((i = 0; i < 10; i++)); do
  echo "$i"
done
```

## 🌊 Loop flow

The `break` and `continue` statements are used to control the execution of a loop.

- Stop when a match found:

```bash
for editor in nvim vim nano; do
  if command -v "$editor" &>/dev/null; then
    EDITOR="$editor"
    break
  fi
done
```

- Skip non-directories:

```bash
for item in ~/Projects/*; do
  [[ -d "$item" ]] || continue # Skip anything that isn't a directory
  echo "Project: $(basename "$item")"
done
```





---

<small>Sources:</small>
<small>• https://linuxize.com/post/bash-for-loop</small>
