# Zinc

Zinc is a local, replaceable host for Circuitry turns.

It stores packets and threads, builds context for source processes, streams source-process output, and records each Circuitry advance.

```text
Packet  = immutable byte record
Thread  = stored conversation made from packet ranges
Context = prepared loop input built from a Thread
```

The default agent directory is yours to edit. The installer prepares its Python environment.

## Pages

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Packets and Threads](Packets-and-Threads)
- [Context](Context)
- [Continuation Loop](Continuation-Loop)
- [Source Processes](Source-Processes)
- [OpenAI Responses Adapter](OpenAI-Responses-Adapter)
- [Shell Source Process](Shell-Source-Process)
- [CLI](CLI)
- [Install](Install)
- [Troubleshooting](Troubleshooting)
- [Examples](Examples)
