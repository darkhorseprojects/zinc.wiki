# Development

`src/history.lua` publishes `zinc.history`. Private runtime ownership remains `src/internal/model.lua`, `memory.lua`, and `run.lua`. Root `design.md` publishes `zinc.design`; root `host.md` publishes `zinc.host` without adding production Lua.

```sh
lx test
lua tools/benchmark.lua
agent check --directory . --entry zinc.md --lua-memory 96MiB
```

Qualification covers capability discovery, failed tool results, template/tokenizer validation, bounded and unbounded SSE, output/tool/shared model-call budgets, sequential tools, actor isolation, statement finalization, independent retrieval limits, malformed completion, and Store ordering.

The runtime line gate counts only `src/**/*.lua` and permits at most 549 nonblank lines. Markdown, tools, tests, vendor code, and generated data are excluded.
