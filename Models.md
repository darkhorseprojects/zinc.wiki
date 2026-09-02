# Models

Chat compatibility requires `/v1/chat/completions`, `/apply-template`, `/tokenize`, Jinja tool calling, and the `run_lua` tool. Reranker compatibility requires `/v1/rerank`, `/tokenize`, finite scores, and unique zero-based indices.

Zinc renders and tokenizes the actual messages, tool schema, and generation prefix. Generation receives the context left after the minimum output reserve.

HTTP is blocking and bounded by the PA host grant. Zinc parses CRLF-normalized SSE events from the complete bounded response, limits each event, requires `[DONE]`, validates finish reasons, rejects duplicate tool IDs and malformed indices, and executes calls in model order. `parallel_tool_calls` is false.

`models.ini` records the pinned deployment. Endpoint protocols define runtime compatibility.
