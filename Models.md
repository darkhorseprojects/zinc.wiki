# Models

Chat compatibility requires an OpenAI-style non-stream completion endpoint, tokenization, the embedded Jinja tool template, and the `run_lua` function tool. Reranking requires an endpoint returning finite scores and unique zero-based result indices, plus tokenization. Trusted `model.origin`, `model.chat.endpoint`/`tokenize`, and `model.rerank.endpoint`/`tokenize` live in `package/zinc.md`, defaulting to `/v1/chat/completions`, `/tokenize`, and `/v1/rerank` on one llama-server origin. They are not caller-supplied opaque overrides.

`models.ini` identifies the chat and reranker through `hf-repo` and `hf-file`; the router resolves them through the
standard Hugging Face cache. The official MiniCPM5-2B Q4_K_M generation settings are:

```text
temperature = 1.0
top-p = 0.95
min-p = 0.0
```

The local llama.cpp fork includes upstream MiniCPM5 XML tool parsing (commit `c818263f`). The model supports 131,072 tokens; the router allocates a measured 65,536-token context, enough for Zinc's default retrieval and output budgets. Zinc package releases contain no model files or symlinks.

Zinc does not render the chat template itself. The server applies its embedded template. A completion normalizes to reasoning, content, calls, and OpenAI wire calls. Calls take precedence over mixed content; content without calls completes; truncated and outputless completions fail.

Every generated Lua source is tokenized before Store admission. Every accepted Eval result is tokenized and retained without a second quota check. Retrieval uses the same chat tokenizer for exact fitting.

Parallel calls are submitted through one table-form `pa.eval`. Current PA returns `{ok,value}` for each source, preserving individual tracebacks and source order.
