# Update

Check the installed and latest versions:

```bash
zn update --check
```

Update the current binary:

```bash
zn update
```

The update command prints stage-based progress:

```text
Zinc update
  current -> latest

  resolve   [########################] 100% latest
  download  [########################] 100% zn-x86_64-linux
  verify    [########################] 100% sha256
  prepare   [########################] 100% permissions
  install   [########################] 100% binary
```
