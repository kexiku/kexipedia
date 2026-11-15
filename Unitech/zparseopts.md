`zparseopts` is a built-in [[Zsh]] utility that extracts command flags and options directly into [[arrays]].

## 🗃️ Usage

- Exctract options into the `opts` array:

```zsh
zparseopts -D -E -A opts -- a: -long-option:

# -D: Delete matched options from the positional parameters ($@)
# -E: Allow flags and positional arguments to be mixed
# -A: Store options into an associative array
```
