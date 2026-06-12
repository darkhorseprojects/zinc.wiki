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
  v0.6.9 -> v0.6.10

  resolve   [########################] 100% v0.6.10
  download  [########################] 100% zn-x86_64-linux
  verify    [########################] 100% sha256
  prepare   [########################] 100% permissions
  install   [########################] 100% binary
```
