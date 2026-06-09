# Runtime

The Zinc runtime leverages the **Limbo** database engine (an open-source Rust-native implementation compatible with the SQLite format) to record state and trace histories.

## Database Schema

The database (`zinc.db`) initializes five tables:

### 1. `circuitry_docs`
Stores the source code of executed shapes.
- `id`: unique text ID.
- `path`: path to shape file.
- `name`: shape name.
- `source`: shape file contents.
- `updated_at`: UNIX timestamp.

### 2. `runs`
Tracks active and finished shape runs.
- `id`: unique run ID.
- `doc_id`: links to `circuitry_docs`.
- `status`: status string (`running`, `finished`).
- `started_at`: UNIX timestamp.
- `finished_at`: UNIX timestamp.

### 3. `actions`
Logs execution commands run inside the REPL loop.
- `run_id`: links to `runs`.
- `seq`: sequence number.
- `action`: command text.
- `status`: execution status.
- `output_path`: path to truncated logs in the OS temporary directory.

### 4. `approvals`
Saves authorization decisions for executed commands.
- `id`: unique approval hash.
- `run_id`: links to `runs`.
- `command`: command pattern.
- `decision`: decision string (`allow`, `confirm`, `deny`).
- `created_at`: UNIX timestamp.

### 5. `packages`
Indexes installed packages.
- `name`: package name.
- `version`: package version.
- `source`: source path/remote URI.
- `scope`: package scope (`global`, `workspace`).
- `path`: package location on disk.
- `status`: status string (`installed`).
- `installed_at`: UNIX timestamp.
- `checked_at`: UNIX timestamp.
