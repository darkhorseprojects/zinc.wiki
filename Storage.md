# Storage

Schema v8 stores role-bearing immutable packets, stable block heads, one thread identifier, independent visual/context revisions, and fork groups.

```sql
packets(id, sources, role, author, at, bytes)
threads(id, identifier, visual_revision, context_revision, body_packet, body_to, context_packet, context_to, prompt_tokens, updated, parent_thread, origin_point, baseline_packet, baseline_to)
fork_points(id, block_id)
fork_members(point_id, thread_id)
```

A head packet contains ordered `{id,slice}` block references. Stable block IDs survive content packet replacement, reorder, source application, and forks. Opaque revision strings provide CAS without exposing head identities to Web.

`role` records conversational purpose; `author` records who created the current bytes. Human edits preserve an existing role. Direct sources remain ordered, range-exact, and duplicate-preserving.

The visual head is complete history. The context head may retain, summarize, or omit visual lineage. Visual edits invalidate only affected context derivations. Compaction never changes visible history.

A new fork references an existing head plus an inclusive block boundary and initially writes no copied head packet. Fork baselines remain GC roots. Returning to baseline deletes the fork and cleans one-member groups.

Overflow files live in `packets/`, use leaf filenames, and are validated by exact size and retained tail. Reachability starts from visual heads, context heads, baselines, block slices, and recursive packet sources.

Schema v8 is fresh-only. Other versions are rejected rather than migrated.
