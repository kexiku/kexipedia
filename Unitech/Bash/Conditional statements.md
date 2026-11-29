Very often there is a need to run a command only if a certain *condition* is met.

For example, you might want to run `cp source.txt destination.txt` only if `source.txt` exists.

In [[Bash]], you can do that like this:

```bash
if [[ -e source.txt ]]; then
  cp source.txt destination.txt
fi
```

The `[[ CONDITION ]]` contains a test [[conditional expressions|conditional expression]] which returns an [[exit status]] of zero if `CONDITION` is true, and a non-zero exit status otherwise.

You can use an arbitrary command status as a conditional as well:

```bash
if grep -q needle haystack.txt; then
  echo Found the needle!
fi
```





---

<small>Sources:</small>
<small>• https://en.wikibooks.org/wiki/Bash_Shell_Scripting/Conditional_Expressions</small>
<small>• https://www.w3schools.com/bash/bash_conditions.php</small>
