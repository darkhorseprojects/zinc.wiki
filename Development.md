# Development

Lux locks Lua 5.5, lunajson, and the vendored `lsqlite3complete` package. SQLite enables FTS5 and omits loadable extensions.

The raw Cygnet release is an index-build input only. `tools/cygnet_index.lua` publishes one self-contained runtime database. Release jobs verify its source identity and checksum rather than rebuilding it on every platform.

Deterministic tests cover SSE, SQLite, Cygnet, retrieval, and the run-loop state machine. Live conformance tests cover the pinned chat model, tool continuation, reranking, temporary and durable full-agent execution, parallel tools, and cancellation.

A platform is supported only after the complete PA→Zinc path passes natively with locked offline resolution.
