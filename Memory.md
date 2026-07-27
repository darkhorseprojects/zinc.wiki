# Memory

Zinc stores one history in `state/database.sqlite3`.

```text
runs(id, parent, actor, status, result, created)
slices(idx, run, actor, data, overflow, search)
trails(head, position, slice)
```

`runs.actor` is the opaque identity supplied for that invocation. Run status is `active`, `complete`, `merged`, `discarded`, or `failed`. Slices use internal role names such as `request`, `zinc`, and `circuitry`.

SQLite foreign keys, `STRICT` tables, WAL mode, and full synchronous writes protect the stored shape. Porter and trigram FTS5 tables are derived indexes maintained by triggers.

## Slices and overflow

Requests, provider responses, tool outputs, and merge markers are Slices. Zinc encodes each exact value with `dkjson`. Only string leaves enter `search`; object keys and numeric structure do not affect recall.

If an encoded value exceeds `slice_bytes`, Zinc writes the exact JSON to `state/slice-<idx>.json`. The row keeps the spill path and a bounded valid UTF-8 tail. Recent and recalled context may use that tail. A current Run requires the exact value and fails with:

```text
current continuation payload is unavailable
```

if its spill file has disappeared.

## Retrieval

Before a provider call, Zinc takes a fresh Slice snapshot and gathers:

```text
complete current Run
bounded contiguous recent history
Porter FTS candidates
trigram FTS candidates after a Porter miss
Trail neighbors within degrees
```

A recursive CTE starts from ranked FTS candidates. Trail weight halves at each edge. The active Run and already selected recent Slices are excluded from recall.

The query frontier contains the original request, latest provider response, and tool outputs from that turn. Recalled memory does not become a new query by itself.

## Request budget

Current-Run items and actor/profile context are mandatory. Zinc drops recent items oldest first until the serialized provider request fits. It then admits recalled items one at a time while space remains.

If mandatory content alone exceeds `request_bytes`, Zinc raises:

```text
mandatory provider request exceeds request_bytes
```

The defaults are `request_bytes = 32768`, `recent_bytes = 4096`, `slice_bytes = 32768`, and `degrees = 2`.
