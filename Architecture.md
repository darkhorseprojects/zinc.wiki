# Architecture

```text
Circuitry = document/source-process stepping
Zinc      = packets, threads, context, UI, configured turn loop
```

A Zinc turn is a Circuitry document, usually `agent/turn.md` in the editable Zinc home.

The default turn calls the configured `$completions` HTTP endpoint directly (Circuitry has native HTTP/SSE source support; no sidecar script is involved). That source entry may return `response` to stop the turn or `circuitry` to hand Zinc another Circuitry document to advance and continue.

Zinc records packets and source results. It has no provider tool bridge, shell mediation layer, or separate command language. A single host policy gates the configured `$shell`: if `allowlist` is non-empty in config, shell invocations whose command head isn't listed are rejected before they spawn. Every other source (the turn's own declared sources, HTTP endpoints, nested Circuitry documents) is trusted and passes through untouched.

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

## Turn outcome

Only the *last* entry advanced in a step decides the outcome:

```text
last entry binds response  -> turn ends, response becomes the assistant packet
last entry binds circuitry -> Zinc advances the returned document, then continues the turn
otherwise (reasoning only) -> loop continues with updated context
```
