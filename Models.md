# Models

Zinc uses a pinned `kinexis-eu/llama.cpp` revision with Nemotron reranker support. One router endpoint serves chat and reranking; it may manage a child process for each loaded model.

`models.ini` defines `chat` and `rerank` presets. `models.lock` records the repository commit, Hugging Face revisions, and GGUF checksums.

The chat contract is streaming OpenAI-compatible `/v1/chat/completions` with `run_lua` tools. The rerank contract is `/v1/rerank` with `model`, `query`, `documents`, and `top_n`.

`tools/model_chat.lua` and `tools/model_rerank.lua` launch one model at a time for diagnosis. Normal operation uses the router preset. There is no vLLM or Python fallback.
