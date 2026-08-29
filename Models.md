# Models

Zinc uses the pinned `kinexis-eu/llama.cpp` revision with Nemotron reranker support. One router endpoint serves chat, template rendering, tokenization, and reranking.

`models.ini` gives LFM2.5-2.6B its native 131,072-token context and gives Nemotron its supported 8,192-token reranking context. `models.lock` records the fork commit, Hugging Face revisions, and GGUF checksums.

Before each chat request Zinc sends the actual messages and `run_lua` schema to `/apply-template`, counts the returned prompt through `/tokenize`, and sets `max_tokens` to the context still available. There is no fixed 8K output cap. A request must leave at least 4K tokens for generation.

The chat contract is streaming OpenAI-compatible `/v1/chat/completions`. The rerank contract is `/v1/rerank` with `model`, `query`, `documents`, and `top_n`. Reranker passages are counted with the reranker tokenizer and kept within 8K tokens.

`tools/model_chat.lua` and `tools/model_rerank.lua` launch one model at a time for diagnosis. Normal operation uses the router preset. There is no alternate provider or tokenizer fallback.
