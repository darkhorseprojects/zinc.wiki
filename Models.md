# Models

Chat compatibility requires `/v1/chat/completions`, `/apply-template`, `/tokenize`, Jinja tool calling, and `run_lua`. Reranker compatibility requires `/v1/rerank`, `/tokenize`, finite scores, and unique zero-based indices.

Zinc renders the actual messages, tool schema, and generation prefix, then tokenizes that prompt exactly. Generation receives the remaining context after the configured minimum output reserve. Reranker passages are selected by exact tokenizer results.

Model limits live in their model records. `models.ini` is the pinned deployment, while the explicit endpoint protocols define runtime compatibility.
