# Models

Chat compatibility requires non-stream `/v1/chat/completions`, `/tokenize`, the embedded Jinja tool template, and the `run_lua` function tool. Reranking requires `/v1/rerank`, `/tokenize`, finite scores, and unique zero-based result indices.

`models.ini` identifies the chat and reranker through `hf-repo` and `hf-file`; the router resolves them through the
standard Hugging Face cache. The official LFM2.5-2.6B generation settings are:

```text
temperature = 0.1
top-k = 50
repetition penalty = 1.1
```

Zinc does not render the chat template itself. The server applies its embedded template. A completion normalizes to reasoning, content, calls, and OpenAI wire calls. Calls take precedence over mixed content; content without calls completes; truncated and outputless completions fail.

Every generated Lua source is tokenized before Store admission. Every accepted Eval result is tokenized and retained without a second quota check. Retrieval uses the same chat tokenizer for exact fitting.

Parallel calls are submitted through one table-form `pa.eval`. Current PA returns `{ok,value}` for each source, preserving individual tracebacks and source order.
