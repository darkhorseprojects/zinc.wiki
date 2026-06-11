# Runtime

Zinc stores runtime state in Limbo through `limbo-zig`.

The global database lives at `~/.zinc/zinc.db`. A workspace database lives at `<workspace>/.zinc/zinc.db` when Zinc finds a workspace.

## Tables

### `circuitry_docs`

Stores executed shape source.

- `id`
- `path`
- `name`
- `source`
- `updated_at`

### `runs`

Tracks one shape execution.

- `id`
- `doc_id`
- `status`
- `started_at`
- `finished_at`

### `actions`

Records governed-shell commands.

- `id`
- `run_id`
- `seq`
- `action`
- `cwd`
- `status`
- `approval`
- `stdout_uri`
- `stderr_uri`
- `metadata_json`

### `approvals`

Stores authorization decisions.

- `id`
- `run_id`
- `kind`
- `subject`
- `decision`
- `created_at`

### `packages`

Indexes installed packages in the global store.

- `name`
- `version`
- `source`
- `scope`
- `path`
- `status`
- `installed_at`
- `checked_at`

### `config`

Stores key/value configuration in both global and workspace databases.

- `key`
- `value`
