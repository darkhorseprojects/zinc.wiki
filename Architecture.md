# Architecture

```text
immutable packets ── visual head  ── stable block manifest ── Solid virtual rows
                  └─ context head ── Circuitry turn          └─ per-block Lexical
```

Zinc owns immutable role-bearing packets, stable block manifests, visual/context heads, fork groups, completion events, and Store transactions. Solid owns thread rows, order, loading, metadata, gutters, and virtualization. Lexical owns editing and selection inside one loaded block.

Web first receives a lightweight manifest, then loads visible block payloads in batches. A save sends the complete stable-ID order and only changed blocks. Save acknowledgements update manifest metadata without reopening editors. Clean offscreen editors detach; focused and dirty rows remain pinned.

Canonical Zinc packet formats project to ordinary rich text and specialized Equation, TSX preview, Reasoning, Shell, Recall, and Error nodes. PacketNode and MarkdownMarkerNode are not part of schema v8. Solid rows provide packet boundaries; ordinary TextNodes retain Markdown source characters.

ZincHost derives role-aware Markdown directly from packet formats. It supplies data and events to Circuitry but no provider prompt. `turn.md` and definitions own provider requests and prompting. Raw context has no packet IDs or source annotations.

The backend validates HTTP, serves theme variables and assets, and carries SSE. Zinc has no accounts, authentication, CRDT, merge engine, or hidden complete browser document.
