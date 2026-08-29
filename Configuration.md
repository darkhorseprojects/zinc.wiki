# Configuration

`zinc.md` contains the complete operator configuration. Modules receive the unchanged root table.

Core records:

- `store`: `false` or a package-relative durable database filename;
- `cygnet`: the self-contained generated semantic index;
- `models.chat`: chat, template, and tokenizer endpoints plus the router alias;
- `models.rerank`: rerank and tokenizer endpoints plus the router alias;
- `host`: PA file roots, HTTP origins, variables, commands, and operation limits.

Model context uses model tokens:

- `max_model_context_tokens = 131072` matches LFM2.5-2.6B;
- `min_model_output_tokens = 4096` is the minimum room required before inference;
- generation receives every token remaining after the rendered prompt;
- `max_chronological_window_tokens = 32768` bounds recent records;
- `max_retrieval_window_tokens = 32768` separately bounds semantic records;
- `max_rerank_passage_tokens = 8192` matches Nemotron's supported passage length.

`max_grounding_tokens` counts SQLite FTS lexical tokens. It is not a model-token budget. Host HTTP and stored-record limits remain bytes because they bound transport and persistence resources.

The Program constructs PA host capabilities, models, optional Store/Cygnet/retrieval, and one continuation loop. Markdown owns operator policy. Reusable behavior stays in `src/*.lua`.
