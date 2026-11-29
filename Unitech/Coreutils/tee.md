Write the standard input to both standard output *and* one or more files.

## 🫖 Usage

By default, `tee` replaces the content of the target file.

To preserve the file content, use `-a` flag:

```bash
<program> | tee -a output.txt
```
