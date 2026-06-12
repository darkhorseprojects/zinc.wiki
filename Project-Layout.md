# Project Layout

Zinc keeps durable state in `.zinc/` and large or short-lived bytes in the operating system temporary directory.

## Workspace

```text
<workspace>/
  .zinc/
    config.yaml
    zinc.db
    packages/
```

Workspace state stores local documents, runs, plans, parts, values, actions, approvals, and config.

## Global

```text
~/.zinc/
  config.yaml
  zinc.db
  packages/
```

Global state stores installed packages and config that are not tied to one workspace.

## Temporary output

Command stdout, stderr, model artifacts, and large value previews can be referenced from traces with `zinc://` URIs.

Typical temp layout:

```text
<tmp>/zinc/
  runs/
    <run_id>/
      stdout
      stderr
      values/
      reasoning/
      artifacts/
```

The database stores stable metadata and URIs. Large bytes do not need to pollute the project tree.
