A *command substitution* (`$()`) is a [[Bash]] mechanism that executes a command in a [[Subshells|subshell]] and replaces it with its [[Standard streams|standard output]].

## 👟 Usage

- Assign a [[pwd|current directory path]] to a variable:

```bash
current_dir=$(pwd)
```

- Change the default [[Shell types|login shell]] to bash:

```bash
chsh -s $(which bash)
```





---

<small>Sources:</small>
<small>• https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html</small>
