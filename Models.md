# Models

Chat compatibility requires `/v1/chat/completions`, `/apply-template`, `/tokenize`, Jinja tool calling, and `run_lua`. Reranker compatibility requires `/v1/rerank`, `/tokenize`, finite scores, and unique zero-based indices.

Zinc renders and tokenizes the exact messages, capability-bearing system prompt, tool schema, and generation prefix. If `maximum_output_tokens` is supplied, prompt plus maximum must fit context. Otherwise generation receives the model’s remaining physical context.

Each model HTTP call receives optional invocation timeout/request/response limits. Zinc validates dense tokenizer arrays, CRLF-normalized SSE boundaries, optional event bytes, exactly one `[DONE]`, no post-completion data, accepted finish reasons, dense nonnegative tool indices, unique nonempty IDs, strict `run_lua` arguments, and configured tool count when present. `parallel_tool_calls` is false and execution is sequential.

`models.ini` records the pinned deployment. Endpoint protocols define runtime compatibility.
