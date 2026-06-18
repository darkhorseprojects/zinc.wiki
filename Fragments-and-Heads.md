# Fragments and Heads

Zinc records lineage as immutable nodes and mutable heads.

## Terms

| Term | Meaning |
| --- | --- |
| **blob** | Exact bytes stored inline when small or by hash/path when large. |
| **node** | Immutable lineage record: kind, key, parent, request blob, output blob, and time. |
| **head** | Mutable pointer from a `(kind, key)` pair to its current node. |
| **request** | Exact context bytes Zinc sent to package software. |
| **output** | Exact bytes package software returned. |

## Storage

```text
lineage_blobs(id, size, bytes, path, at)
lineage_nodes(id, kind, key, parent, request, output, at)
lineage_heads(kind, key, node, at)
```

Nodes do not change. Heads move as work advances. A revert is a head move to an existing node, not a new node.

## Inspecting

```bash
zn inspect zinc://fragments
zn inspect zinc://heads
```

## Boundary

Zinc stores byte-exact records. It does not interpret request or output content; that belongs to the package.
