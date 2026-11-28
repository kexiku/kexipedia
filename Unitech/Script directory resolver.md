```bash
ROOT_DIR=$(dirname "$(realpath "${BASH_SOURCE[0]}")")

source "$ROOT_DIR/lib/config.sh"
source "$ROOT_DIR/lib/helpers.sh"
# etc.
```

## 🔍 Details

1. [[BASH_SOURCE]]
2. [[realpath]]
3. [[dirname]]
4. [[Command substitution]] (`$()`)
5. [[Logical operators]] (`&&`)

> [!info]
> There is an alternative idiom to resolve script directory:
> 
>```bash
>ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
>```
> However, it's not recommended to use since it doesn't resolve [[Symbolic links|symlinks]] by default.
