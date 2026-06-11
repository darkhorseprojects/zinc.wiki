# Zinc 0.6

Zinc is a local runtime boundary for Circuitry 0.6 action-shapes.

It loads a `.circuitry.yaml` shape, prepares its inputs, opens a governed shell for environment work, records traces in Limbo, and settles outputs.

Zinc does not define graph nodes, model providers, agents, sessions, or workflow topology. Circuitry supplies the action shape; Zinc supplies local execution, policy, persistence, and package resolution.

## The center

```text
Circuitry shape -> governed local action -> recorded result
```

## Pages

- [[Architecture]]
- [[Circuitry 0.6 Shapes|Graphs]]
- [[Configuration]]
- [[Project Layout|Project-Layout]]
- [[Runtime]]
- [[Governed Shell & Policies|Tools]]
- [[Packages]]
- [[Traces & URIs|Sessions]]

## Vocabulary

| Term | Meaning |
| --- | --- |
| shape | A Circuitry 0.6 YAML action-shape with `takes`, `does`, and `gives` |
| run | One execution record for a shape |
| action | A local command attempted inside the governed shell |
| policy | Rules deciding whether actions are allowed, confirmed, or denied |
| approval | A persisted authorization decision |
| workspace | A directory with local `.zinc/` state |
| Limbo | The SQLite-compatible database engine Zinc links through `limbo-zig` |
