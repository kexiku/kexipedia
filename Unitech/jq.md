`jq` is a lightweight, flexible command-line [[JSON]] processor for [[Linux]] and other [[Unix]]-like systems.

It allows you to slice, filter, map, and transform JSON data directly in your [[shell]].

## 📑 Usage

- Get unchanged JSON (pretty-prints by default):

```bash
jq . user.json
jq -r . user.json # Output raw strings
```

- Extract a specific property:

```bash
jq -r '.name' user.json # "Alice"
```

- Extract all entries from array:

```bash
jq -r '.birds[]' animals.json
```

- Get indexed array (useful for arrays of objects):

```bash
jq -r '.users | to_entries[]
 | .key as $i
 | .value as $obj
 | ["id", "name", "email"][]' users.json
 
# That wraps each array element with its position:
# { "key": 0, "value": { "id": 1, "name": "Alice", ... } }
# { "key": 1, "value": { "id": 2, "name": "Bob", ... } }
# { "key": 1, "value": { "id": 3, "name": "Casey", ... } }  
# etc.
```

- Convert array to Tab-Separated Values (TSV):

```bash
jq -r '.[]
| [.id, .name, .email]
| @tsv' users.json
```

- Fallback to default value:

```bash
jq -r '.[]
| [(.name // "user")]
|' users.json
```

- Check if array is empty:

```bash
jq -r '.reptiles | length == 0' animals.json
```

- Extract keys:

```bash
jq -r 'keys' file.json # Get alphanumerically sorted keys
jq -r 'keys_unsorted' file.json # # Get unsorted keys
```





---

<small>Sources:</small>
<small>• https://www.baeldung.com/linux/jq-command-json</small>
