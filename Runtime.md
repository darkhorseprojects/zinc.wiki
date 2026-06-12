# Runtime

Zinc stores runtime state in Limbo through `limbo-zig`.

The global database lives at `~/.zinc/zinc.db`. A workspace database lives at `<workspace>/.zinc/zinc.db` when Zinc finds a workspace.

## Run flow

1. Load the input file.
2. Parse, confirm, and normalize the Circuitry document.
3. Store document values, parts, bindings, and diagnostics.
4. Load a plan from stored facts.
5. Build the needed frontier from requested outputs.
6. Execute ready parts.
7. Store values, plans, reasoning, artifacts, and child traces as payload blobs.

## Parallel execution

```yaml
runtime:
  parallel: true
  max_parallel: 2
```

Graph-level `zinc.runtime` can override config settings for one document. Workers collect part results. The parent run commits them in plan order.

## Values

Run values are stored with their value name, type label, and blob payload. They can be read through `zinc://run/<run_id>/value/$name`.
