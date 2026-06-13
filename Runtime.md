# Runtime

Zinc stores runtime state in Limbo through `limbo-zig`.

The global database lives at `~/.zinc/zinc.db`. A workspace database lives at `<workspace>/.zinc/zinc.db` when Zinc finds a workspace.

## Run flow

1. Load the input file.
2. Parse, confirm, and normalize the Circuitry document.
3. Store document values, parts, bindings, and diagnostics with paths.
4. Store the run inputs.
5. Store plan steps.
6. Execute ready parts.
7. Commit part values, statuses, reasoning, artifacts, adapter request/response text, and action output as DB rows.
8. Store final outputs.

Filesystem files are source material or external-process transport. The database owns run state and trace state.

## Parallel execution

```yaml
runtime:
  parallel: true
  max_parallel: 2
```

Graph-level `zinc.runtime` can override config settings for one document. Workers collect part results. The parent run commits them in plan order.

## Values

Run values are stored under `values/<name>` paths. Circuitry `$` value names drop the `$` in paths.

```text
zinc://runs/<run_id>/values/answer
zinc://runs/<run_id>/parts/answer
zinc://runs/<run_id>/reasoning/answer
zinc://runs/<run_id>/artifacts/answer/response/raw
```
