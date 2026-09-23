# Models

Chat compatibility requires OpenAI-style SSE chat completions, tokenization, the embedded Jinja tool template, and the `run_lua` function tool. Reranking requires an endpoint returning finite scores and unique zero-based result indices, plus tokenization. Trusted `model.origin`, `model.chat.endpoint`/`tokenize`, and `model.rerank.endpoint`/`tokenize` live in `package/zinc.md`, defaulting to `/v1/chat/completions`, `/tokenize`, and `/v1/rerank` on one llama-server origin. They are not caller-supplied opaque overrides.

`models.ini` identifies the chat and reranker through `hf-repo` and `hf-file`; the router resolves them through the
standard Hugging Face cache. The official MiniCPM5-2B Q4_K_M generation settings are:

```text
temperature = 1.0
top-p = 0.95
min-p = 0.0
```

The local llama.cpp fork includes upstream MiniCPM5 XML tool parsing (commit `c818263f`). The model supports 131,072 tokens; the qualified router context is 32,768 for chat and 4,096 for reranking. Default chronological/semantic budgets are 4,096/2,048 tokens; oversized caller overrides can exceed the configured context. Zinc package releases contain no model files or symlinks.

Zinc does not render the chat template itself. The server applies its embedded template. SSE deltas are assembled into reasoning, content, calls, and OpenAI wire calls; incomplete tool arguments are never evaluated. Complete source text is stored only after model finish; `finish_reason=length`, missing `[DONE]`, and outputless completions fail with operator diagnostics. Thinking is off by default: in a cloned-Store replay, one MiniCPM5 request exhausted 8,192 thinking tokens without replying but completed in 43 tokens with thinking disabled. It remains an explicit config option.

Every generated Lua source is tokenized before Store admission. Eval results are UTF-8 bounded before tokenization and Store admission; over-quota results become coordinate-bearing omission markers rather than overdrawn balances. Retrieval uses the same chat tokenizer for exact fitting.

Parallel calls are submitted through one table-form `pa.eval`. Current PA returns `{ok,value}` for each source, preserving individual tracebacks and source order.
