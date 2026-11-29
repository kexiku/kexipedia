Cut a specific part of a file and print it to the [[Standard streams|standard output]].

## ✂️ Usage

- Set the field delimiter (default is tab):

```bash
cut -d '\t'
```

- Select a specific field to extract:

```bash
cut -d ':' -f 1 /etc/passwd # Outputs a list of usernames
```

- Cut specific characters or character ranges:

```bash
cut -c 1-5 file.txt
```





---

<small>Sources:</small>
<small>• https://itsfoss.com/cut-command</small>
