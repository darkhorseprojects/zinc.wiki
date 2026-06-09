# Project Layout

Zinc manages state locally within your project workspace, globally in your home directory, and leverages the OS temporary directory for short-lived execution files.

## Workspace layout

A project workspace contains a local `.zinc/` directory:

```text
<workspace_root>/
  .zinc/
    config.yaml      Local workspace configuration settings
    zinc.db          Limbo database (runs, approvals, documents)
    packages/        Symlinks/copies of installed package contents
```

## Global layout

When run outside a workspace (or globally), Zinc uses:

```text
~/.zinc/
  config.yaml        Global configuration settings
  zinc.db            Global Limbo database
  packages/          Globally installed packages
```

## Temporary Execution Logs

Short-lived run execution outputs (such as `stdout`, `stderr`, and artifacts from actions) are stored outside the workspace in the system's temporary directory (e.g., `/tmp/zinc/` on Linux/macOS or `%TEMP%\zinc\` on Windows) to avoid polluting workspaces:

```text
<os_temp_dir>/zinc/
  runs/
    <run_id>/
      stdout         Captured standard output of run actions
      stderr         Captured standard error of run actions
      artifacts/     Generated run artifacts
```

The database file `zinc.db` stores all trace logs, documents, runs, approvals, and packages in a unified Limbo database schema.
