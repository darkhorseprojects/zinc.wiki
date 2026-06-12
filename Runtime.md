# Runtime

Zinc stores runtime state in Limbo through `limbo-zig`.

The global database lives at `~/.zinc/zinc.db`. A workspace database lives at `<workspace>/.zinc/zinc.db` when Zinc finds a workspace.

## Run flow

1. Load the input file.
2. Confirm shape wiring through the parser package.
3. Load config and package aliases.
4. Build the needed frontier from requested outputs.
5. Execute ready parts.
6. Store values, plans, reasoning, artifacts, and child traces.

## Parallel execution

```yaml
zinc:
  runtime:
    parallel: true
    max_parallel: 2
```

Workers collect part results. The parent run commits them in plan order.

## Values

Run values are stored with their value name, type label, and text value. They can be read through `zinc://run/<run_id>/value/$name`.
