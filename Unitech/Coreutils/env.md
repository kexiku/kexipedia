Run a program in a modified environment.

## 🧬 Usage

By default, `env` looks for a program executable in the directories listed in `$PATH` [[Environment variables|environment variable]], eliminating the need to specify an absolute path.

It is often found in [[shebang]] lines followed by the interpreter name, making [[scripts]] more portable across systems.

To run a command with a temporary variable:

```
env EDITOR=vim <command>
```