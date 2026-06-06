# Graphs

Zinc runs Circuitry `0.5` graphs.

A graph is explicit YAML. It declares callable exports and named resources. Zinc validates the graph, resolves the selected export, materializes reachable resources, and executes model or run resources.

## Minimal shape

```yaml
circuitry: "0.5"
title: Example

exports:
  main:
    run: assistant
    input:
      user_turn: string

resources:
  assistant:
    model:
      identity: Assistant
      input:
        - $user_turn
      instructions: Answer directly.
```

## Exports

Exports are graph entry points:

```yaml
exports:
  main:
    run: assistant
    input:
      user_turn: string
```

Runtime inputs are referenced as `$name` by reachable resources.

## Resources Zinc materializes

Zinc executes these resource kinds:

- `text`
- `data`
- `file`
- `run`
- `model`

Circuitry owns graph semantics around imports, exports, addresses, schemas, and dependency planning. Zinc owns runtime materialization.

## Text resources

Literal text:

```yaml
resources:
  guide:
    text: Write concisely.
```

Prompt URI:

```yaml
resources:
  bash_guide:
    text:
      uri: prompt:bash-guide
```

File path:

```yaml
resources:
  notes:
    text:
      path: ./NOTES.md
```

## Model resources

```yaml
resources:
  assistant:
    model:
      using: local
      identity: Zinc
      input:
        - $user_turn
        - bash_guide
      tools:
        - read
        - bash
      instructions: |
        Answer the user.
```

Rules:

- `input` is the complete model-visible context list.
- `tools` is the complete callable tool list.
- `using` selects a configured Zinc model id; if omitted, Zinc uses the current model.
- Provider config belongs in Zinc config, not in the graph.

## Run resources

A `run` resource calls another graph export declaratively:

```yaml
resources:
  research:
    run:
      graph: graph:@zinc/example/main
      export: main
      input:
        topic: $user_turn
      schema:
        result: string
```

Use `run` when the graph shape is known ahead of time. Use the `run_graph` tool when the model must choose a graph dynamically at runtime.

## Imports

Local package installs add an import like this to `.zinc/graphs/zinc-loop.circuitry.yaml`:

```yaml
imports:
  packages: "/path/to/project/.zinc/generated/packages.circuitry.yaml"
```

Then package prompt resources are referenced through the imported namespace:

```yaml
input:
  - packages.example_prompt
```

Generated package imports are explicit on purpose. They make installed package context visible in the project graph.

## Authoring rules

- Keep graphs small and inspectable.
- Put request-specific values in export inputs, not permanent source.
- Use imports for reusable modules.
- Use `schema` on `model` and `run` when the output shape matters.
- Validate before running with `zn check`.
- Do not put endpoint secrets or provider details into graphs.
