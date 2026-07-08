# Context

Context is the prepared loop input built from a Thread.

```text
Packet  = immutable byte record
Thread  = stored conversation made from packet ranges
Context = prepared loop input
```

Context is a string. Zinc passes it to Circuitry as `state.context`.

Internal code uses `ThreadBody` for ordered packet ranges and `ThreadText` for editable text plus packet-range mapping. Those are implementation details, not public Zinc concepts.

Small threads become raw text only:

```md
# Raw thread

hello

hi
```

Large threads become a raw tail, head packet refs, and Fibonacci-spaced middle refs. `raw-context-bytes` is the byte budget for both the raw tail and the head refs:

```md
# Head packet refs
- pkt_...
- pkt_... 0:100

# Middle packet refs
- pkt_...
- pkt_...

# Raw tail
...
```

The raw tail is the most recent `raw-context-bytes` of raw packet text. Head refs are sequential packet refs from the start of the thread, up to `raw-context-bytes` worth. Middle refs are Fibonacci-spaced between the head and the tail.

These packet references save token overhead in the prompt context. To inspect a packet's full content, the model returns `circuitry` KDL that runs `zn packet read --packet ID`.

`zn packet read` returns exact packet bytes for those references, including packets whose database row holds an overflow pointer.

The editable thread text and context are related but not the same thing. The editor shows thread text. The turn receives context.
