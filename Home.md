# Zinc

Zinc runs `.circuitry.yaml` systems.

```text
file -> parse -> normalize -> store document facts -> plan from DB -> execute -> store payload blobs
```

## Core commands

```bash
zn run <shape> [name=value ...]
zn inspect <uri-or-file>
zn read <uri-or-file>
zn pkg install <source-or-name>
zn pkg list
zn config
```

## Runtime features

- normalized Circuitry document facts in the local database
- dependency planning from stored values, parts, and bindings
- deterministic result commits
- bounded parallel ready waves
- local shape execution
- package asset execution through named paths
- model adapter execution
- inspectable run values, plans, reasoning, and artifacts
