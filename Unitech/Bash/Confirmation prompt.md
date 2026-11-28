```bash
confirm() {
    local prompt="${1:-Continue?}"
    local reply

    while true; do
        read -rp "$prompt [y/N] " reply
        case "${reply,,}" in # Lowercase the input
            y|yes) return 0 ;;
            n|no|"") return 1 ;;
            *) echo "Please answer y or n." ;;
        esac
    done
}

if confirm "Install the theme?"; then
    # ...installing
else
    echo "Installation aborted." >&2
    exit 1
fi
```

## 🔎 Details

1. [[Functions]]
2. [[Parameter expansion]] (`:-`, `,,`)
3. [[Loops]]
4. [[read]]
5. [[case]]
6. [[echo]]
7. [[Redirection]] (`>&2`)
8. [[exit]]

> [!tip]
> The capital letter in `[y/N]` is a convention that marks the default reply.
> Pressing Enter with empty input returns "no" here.
> 
> Flip it to `[Y/n]` and move `""` to the `y|yes` branch if you want "yes" as the default.
