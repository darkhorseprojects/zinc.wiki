# Runs and Slices

A Run is an ordered durable conversation with one actor. Its identity is the index of its request Slice. Slice indices are monotonic and never reused, including after a discarded subtree is deleted.

The Store has four columns:

| column | meaning |
| --- | --- |
| `idx` | Monotonic Slice identity and global order. |
| `run` | Owning Run identity. |
| `actor` | Actor copied from the request Slice. |
| `data` | Valid JSON payload. |

## Slice forms

- `request` starts a Run and records parent, snapshot, request text, and initial Memory indices.
- `response` records provider output, tool output, or Zinc's final result.
- `merge` records a child becoming part of its active parent.
- `merged` closes the child and points back to its parent.

A final Zinc response completes a Run. A merged child remains durable. Discard deletes the child subtree and its search indices transactionally. Unsettled children are discarded when generated execution exits.

A top-level Run fixes its snapshot before retrieval. Dynamic retrieval during that Run keeps the same snapshot, so concurrent future writes cannot leak in. Children inherit actor and Memory; generated code cannot impersonate another actor.
