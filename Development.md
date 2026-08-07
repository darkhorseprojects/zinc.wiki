# Development

Zinc is a Portable Agents package, not a second runtime.

## Synthetic checks

```sh
agent check --directory . --entry zinc.md
python3 test/lines.py
for suite in store memory llamacpp run environment builder format_discord integration concurrency; do
  python3 "test/$suite.py"
done
```

## Quality checks

`test/memory_models.py` uses the real embedding and reranking models (`Qwen3-Embedding-0.6B` and `Qwen3-Reranker-0.6B`) for multi-hop retrieval, snapshot crowding, and cross-actor isolation.

`test/lfm.py` and `test/lfm_children.py` run natural grounded tasks and multi-turn child executions against the pinned `LiquidAI/LFM2.5-2.6B-GGUF` server. Malformed calls fail normally; Zinc has no XML or output-repair layer.

`bench/memory.py` builds 100,000 indexed Slices and reports build time plus median and p95 retrieval latency.

## Release gates

- all synthetic and real-model tests pass;
- production remains at or below 850 readable lines;
- the 8192-token `llama-server` accepts contexts bounded by `context_bytes`;
- dependency revisions and hashes match `dependencies.lock`;
- README and wiki describe only current behavior;
- the complete diff is reviewed before local commits;
- no remote action is part of the release procedure.
