# Development

`src/history.lua` publishes `zinc.history`. Private runtime ownership is collapsed into `src/internal/model.lua`, `memory.lua`, and `run.lua`. Root `design.md` publishes `zinc.design`.

```sh
lx test
lua tools/benchmark.lua
agent check --directory . --entry zinc.md --lua-memory 96MiB
```

Qualification covers template rendering, tokenization, bounded SSE, chat, reranking, temporary and durable turns, sequential tools, nested-request and turn limits, statement finalization, history, and retrieval.

The runtime line gate counts only `src/**/*.lua` and permits at most 549 nonblank lines. Markdown, tools, tests, vendor code, and generated data are excluded.

