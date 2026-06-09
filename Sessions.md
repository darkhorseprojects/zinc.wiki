# Traces & URIs

All executions and assets are indexed via a read-only navigation surface using the custom `zinc://` URI scheme.

## URI Format

The format parses category and ID to resolve runtime state:

- **`zinc://run/<run_id>`**: Inspects a specific run's history and status.
- **`zinc://run/<run_id>/stdout`**: Resolves the full captured stdout of the run's actions.
- **`zinc://run/<run_id>/stderr`**: Resolves the full captured stderr of the run's actions.
- **`zinc://run/<run_id>/artifact/<name>`**: Resolves an output file generated during the run.
- **`zinc://run/<run_id>/action/<seq>`**: Inspects a specific action command executed in the REPL.
- **`zinc://doc/<doc_id>`**: Resolves the raw source of an executed shape.
- **`zinc://package/<name>`**: Resolves the manifest of an installed package.
- **`zinc://package/<name>/shape/<shape_name>`**: Resolves the shape source code file within a package.
- **`zinc://approval/<approval_id>`**: Inspects a specific policy approval decision.
