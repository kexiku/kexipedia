By default, [[ls]] outputs a simple list of files and directories with no visual distinction between different file types.

To enhance the `ls` readability, you can colorize the output using the `dircolors` command.

## ⚙️ Config

- To generate a default configuration file, run:

```bash
dircolors -b > ~/.dircolors
```

- To apply changes:

```bash
$ eval $(dircolors ~/.dircolors)
```





---

<small>Sources:</small>
<small>• https://www.baeldung.com/linux/ls-output-color-files-directories</small>
<small>• https://dircolors.com</small>

