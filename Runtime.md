# Runtime

Zinc stores runtime state in Limbo through `limbo-zig`.

The global database lives at `~/.zinc/zinc.db`. A workspace database lives at `<workspace>/.zinc/zinc.db` when Zinc finds a workspace.

## Run flow

1. Load a Circuitry file.
2. Confirm it through `circuitry-zig`.
3. Load Zinc config.
4. Merge `zinc.packages` aliases into the run resolution context.
5. Collect top-level `$takes`.
6. Build a value graph from `uses`.
7. Determine requested top-level `$gives`.
8. Plan only the required `uses` entries.
9. Run ready entries with configured parallelism.
10. Store produced values.
11. Settle top-level `gives`.
12. Print final outputs and the run URI.

## Planning

A part is ready when all `$` values in its local `takes` are available.

When `runtime.parallel` is enabled, Zinc collects a ready wave, runs up to `runtime.max_parallel` entries concurrently, and commits the collected part results in plan order. Workers do not mutate the parent run value map directly; they return value, reasoning, and artifact drafts for deterministic parent-thread commit. External and package shape entries run in the same ready waves, with child traces scoped as `parent.child`.

`max_parallel: 0` means Zinc uses the host CPU count.

Zinc detects cycles before execution and reports the involved `$values` and `uses` entries.

Duplicate producers are diagnostics. A value should have one producer in a system unless a future explicit feedback/merge form exists.

## Tables

The runtime stores source documents, runs, plans, parts, values, reasoning, artifacts, package indexes, approvals, and config.

Core records include:

- `circuitry_docs`
- `runs`
- `run_text` with `kind: plan`
- `run_parts`
- `run_values`
- `run_text` with `kind: reasoning`
- `run_text` with `kind: artifact`
- `actions`
- `approvals`
- `packages`
- `config`

Large bytes may live outside the database and be referenced by URI.
