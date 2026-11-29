`if` statement in [[Bash]] allows to specify multiple commands to run if the conditional expression succeeds.

You can use `else` clause to specify one or more commands to run instead if the conditional expression fails:

```bash
if [[ -e source.txt ]] then
  echo 'source.txt exists; copying to destination.txt.'
  cp source.txt destination.txt
else
  echo 'source.txt does not exist; exiting.'
  exit 1 # terminate the script with a nonzero exit status (failure)
fi
```

To check multiple conditions in sequence, use `elif` statement:

```bash
if [ $num -gt 10 ]; then
  echo "Number is greater than 10"
elif [ $num -eq 10 ]; then
  echo "Number is exactly 10"
else
  echo "Number is less than 10"
fi
```





---

<small>Sources:</small>
<small>• https://en.wikibooks.org/wiki/Bash_Shell_Scripting/Conditional_Expressions</small>
<small>• https://www.w3schools.com/bash/bash_conditions.php</small>
