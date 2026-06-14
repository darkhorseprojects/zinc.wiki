# Project Layout

Zinc can use workspace and global Zinc directories.

Workspace:

```text
.zinc/
  config.yaml
  packages/
```

Global:

```text
~/.zinc/
  config.yaml
  zinc.db
  packages/
```

`zinc.db` is the Limbo fragment fabric. Its core tables are:

```text
packages
fragments
choices
config
```

Installed package roots usually live under `packages/`, but Zinc stores only the registered root path. Package internals stay in the package directory.

Temporary adapter request files are process artifacts. Durable execution memory is in fragments and choices, not in a run artifact tree.
