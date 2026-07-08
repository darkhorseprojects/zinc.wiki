# Zinc

Zinc is a local, replaceable host for Circuitry turns.

It stores packets and threads, builds context for source processes, streams source-process output, and records each Circuitry advance.

```text
Packet  = immutable byte record
Thread  = stored conversation made from packet ranges
Context = prepared loop input built from a Thread
```

The default `turn.md` is yours to edit. There is no Python runtime or installer environment to prepare; the default turn calls the configured `completions` HTTP endpoint directly, and shell execution is a plain `$shell` source entry.

## Pages

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Packets and Threads](Packets-and-Threads)
- [Context](Context)
- [Continuation Loop](Continuation-Loop)
- [Source Processes](Source-Processes)
- [CLI](CLI)
- [Install](Install)
- [Troubleshooting](Troubleshooting)
- [Examples](Examples)
