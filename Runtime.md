# Runtime

Runtime is the part of Zinc that turns a validated Circuitry graph into effects.

## Resource kinds

Zinc materializes these Circuitry resource kinds:

- `text`
- `data`
- `file`
- `run`
- `model`

Circuitry validates and plans the graph. Zinc reads files, resolves runtime URIs, calls model endpoints, runs child graphs, and executes tools.

## Runtime URIs

Zinc supports URI-backed text resources.

Prompts:

```text
prompt:<id>
```

Inputs:

```text
input:<id>
```

Sessions:

```text
session:current
session:compaction
sessions:index
sessions:dir
session:current:messages:<index>
session:current:tools:<tool-call-id>
```

Byte ranges:

```text
<readable-uri>:bytes=<start>-<end>
```

Use byte ranges for large readable resources when only a section is needed.

## Model calls

A `model` resource builds a system message from:

- identity
- instructions
- tool prompt sections
- runtime URI catalog when `read` is available

It builds user content from the model resource's declared inputs and the export runtime inputs.

The model can only call tools listed by the model resource.

## Tool loop

When the model requests a tool call, Zinc:

1. checks that the tool is declared by the active model resource
2. validates arguments against the tool schema
3. executes the builtin or package handler
4. returns the tool result to the model

Tool success means the tool ran according to its contract. It does not mean the user's broader task is complete. The model should inspect or observe when completion depends on outside state.

## Child graph runs

A `run` resource calls another graph export as part of graph execution.

The `run_graph` tool lets the model request graph execution dynamically at runtime. It is a tool, so it is only available when declared by the active model resource.

## Compaction

Zinc stores session transcripts as JSONL. When rendered session context crosses `runtime.compaction_threshold_percent` of the selected model's configured `context_window`, Zinc can run the compaction graph.

Compaction is graph-driven. The stock compaction graph summarizes earlier context so the current session can continue without rendering everything.

## Recovery

Context recovery uses stored sessions and recovery graphs to reconstruct relevant context after compaction or continuation.

Session storage is internal. Users should treat `.zinc/sessions` as runtime data, not as a hand-authored interface.
