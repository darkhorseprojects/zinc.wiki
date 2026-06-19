# Package Surfaces

A package manifest exposes surfaces:

```yaml
name: unix-bash
version: "0.2.1"
uri: git+https://github.com/darkhorseprojects/darkhorseprojects-packages.git@unix-bash-v0.2.1//unix-bash

surfaces:
  bash:
    python: surfaces/run.py
```

Zinc sends YAML:

```yaml
surface: unix-bash.bash
in:
  command: pwd
out:
  output: $output
  exit: $exit
```

The surface returns YAML top-level fields:

```yaml
output: |
  /home/colin
exit: "0"
```
