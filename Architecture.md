# Architecture

```text
Circuitry = document/source-process stepping
Zinc      = packets, threads, context, UI, configured turn loop
```

A Zinc turn is a Circuitry document, usually `agent/turn.md` in the editable Zinc home.

The default turn runs the configured `python` interpreter with `args "./openai-responses.py"`. That source process may return `response` to stop or `circuitry` to ask Zinc to run another Circuitry document and continue.

Zinc records packets and source results. It has no provider tool bridge, shell mediation layer, or separate command language.

## Data path

```text
append packet
update thread
build context
advance Circuitry
record packets
update thread
build next context
```

Circuitry decides readiness, starts source processes, and binds outputs. Zinc stores packets, serves the web UI, streams observations, and records what Circuitry advanced.
