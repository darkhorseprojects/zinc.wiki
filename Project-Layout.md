# Project Layout

Zinc keeps durable state in `.zinc/` and short-lived command output in the operating system temporary directory.

## Workspace

```text
<workspace>/
  .zinc/
    config.yaml
    zinc.db
    packages/
```

`zinc.db` stores local documents, runs, actions, approvals, and config.

## Global

```text
~/.zinc/
  config.yaml
  zinc.db
  packages/
```

The global database stores packages and config that are not tied to one workspace.

## Temporary output

Command stdout, stderr, and artifacts are referenced from traces with `zinc://` URIs. Large or short-lived bytes should live in the OS temp area rather than polluting the project tree.

Typical temp layout:

```text
<tmp>/zinc/
  runs/
    <run_id>/
      stdout
      stderr
      artifacts/
```
