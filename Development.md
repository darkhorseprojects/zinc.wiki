# Development

The physical tree uses `src/history.lua` for public `zinc.history` and `src/internal/*.lua` for private `zinc.internal.*`. Root `design.md` publishes `zinc.design` and its optional guide.

Run:

```sh
/tmp/lux-install-042/bin/lx test
lua tools/benchmark.lua
agent check --directory . --entry zinc.md --lua-memory 96MiB --process-memory 512MiB --wall-time 2m
```

The locked Lux closure must replay offline. Live qualification covers template rendering, tokenization, long context, chat, reranking, temporary and durable turns, history, retrieval, parallel tools, and correction.
