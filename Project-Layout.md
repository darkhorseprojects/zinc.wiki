# Project Layout

Zinc manages state locally within your project workspace or globally in your home directory.

## Workspace layout

A project workspace contains a local `.zinc/` directory:

```text
<workspace_root>/
  .zinc/
    config.yaml      Local workspace configuration settings
    zinc.db          Limbo database (runs, approvals, documents)
    packages/        Symlinks/copies of installed package contents
    tmp/             Temporary captures of execution outputs
      runs/
        <run_id>/
          stdout     Captured standard output of run actions
          stderr     Captured standard error of run actions
```

## Global layout

When run outside a workspace (or globally), Zinc uses:

```text
~/.zinc/
  config.yaml        Global configuration settings
  zinc.db            Global Limbo database
  packages/          Globally installed packages
  tmp/               Global temporary execution captures
```

The database file `zinc.db` stores all trace logs, documents, runs, approvals, and packages in a unified Limbo database schema.
