# Memory

Database has two source tables:

```text
slices(idx, run, actor, data, overflow)
trails(head, position, slice)
```

Porter and trigram FTS tables are derived indexes.

One request, provider response, Circuitry result/error, or merge marker is one Slice. Values larger than `slice_bytes` spill exactly to an OS temporary file. The persisted reference plus retained UTF-8 tail fits the configured Slice limit. Database alone owns overflow transfer and deletion.

Before every provider request:

```text
fresh snapshot
  → complete current Run
  → contiguous recent slices ≤ recent_bytes
  → Porter recall, or trigram after a Porter miss
  → configured Trail degrees with recency bias
  → exact outbound body ≤ request_bytes
```

The query comes from the original request plus the latest response and tool outputs. Recalled history does not rewrite the query. Trail edges connect a response head to each Slice that produced it. `degrees = 2` can move from a matching Slice to a response and then to another Slice used for that response.

Similarity does not imply agreement. Explicit negative or opposing statements remain relevant when they share the subject terms.

`request_bytes` does not include the provider response. That response is stored and affects the next request as mandatory continuation.
