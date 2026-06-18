# Architecture

Zinc is the runtime and lineage layer between Circuitry shapes, package surfaces, and Limbo storage.

```text
Circuitry  -> shape facts
Zinc       -> package resolution, execution context, and lineage
Packages   -> surface behavior and output meaning
Limbo      -> rows and byte blobs
```

## Layer responsibilities

| Layer | What it owns |
| --- | --- |
| Circuitry | Shape fields, variable flow, diagnostics, and host-field preservation. |
| Zinc | Package identity, selected context, request/response bytes, lineage nodes, and config. |
| Packages | Surface behavior, settings interpretation, model calls, command policy, and response schemas. |
| Limbo | Row storage and byte blobs. |

## Storage shape

Zinc stores lineage in Limbo as package facts, blobs, immutable nodes, and current state. Small request/response blobs live in the database. Large blobs live under Zinc's blob directory and are referenced by hash.

## Run flow

```text
shape file
  -> Circuitry facts
  -> selected package surfaces
  -> selected context on stdin
  -> package request/response bytes
  -> lineage node
```

## Boundary

Zinc keeps package behavior outside the core. Packages define surface, settings, and output meaning; Zinc records the bytes and moves pointers.
