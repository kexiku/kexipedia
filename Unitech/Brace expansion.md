*Brace expansion* in [[Zsh]] is a powerful mechanism used to generate a list of strings from a single pattern.

## ↔️ Usage

Provide a list of strings separated by commas inside curly braces:

```bash
echo {apple,banana,cherry} # apple banana cherry
```

You can generate sequences with `{start..end}` syntax:

```bash
echo {1..5} # 1 2 3 4 5
```

This syntax is commonly used in [[loops]] to iterate over numeric ranges:

```bash
for i in {1..5}; do
  echo "Number: $i"
done
```

A brace expansion is helpful for quick backups:

```bash
cp config.json{,.bak}
# Expands to 'cp config.json config.json.bak' 
```

...or batch file creation:

```bash
mkdir -p project/{bin,lib,src}
# Expands to 'mkdir -p project/bin project/lib project/src'
```
