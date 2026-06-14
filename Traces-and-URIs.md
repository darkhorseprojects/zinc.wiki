# Traces and URIs

Zinc's trace is the open Limbo fragment fabric: packages, fragments, choices, and config.

Current surfaces:

```text
zinc://packages
zinc://packages/<name>
zinc://packages/<name>/<manifest_path>
zinc://fragments
zinc://fragments/<fragment>
zinc://choices
zinc://choices/<choice>
zinc://config
zinc://config/<key>
```

Examples:

```bash
zn inspect zinc://packages
zn inspect zinc://fragments
zn inspect zinc://choices
zn read zinc://packages/openai-responses/config/models
zn read zinc://fragments/<fragment>
zn read zinc://choices/<choice>
```

## Fragment trace

A fragment records durable completed work:

```text
fragment
target
request
result
time
```

Identity:

```text
fragment = hash(target + request + result)
```

## Choice trace

A choice records current memory:

```text
choice
fragment
```

Identity:

```text
choice = hash(target + request)
```

Changing a choice changes future assembly while preserving past fragments. Fragments do not need a separate call, run, value, placement, or note table to remain addressable.
