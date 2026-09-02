# Configuration

`zinc.md` owns operator configuration.

- `memory.store`: `false` for temporary execution or a SQLite path.
- `memory.max_stored_record_bytes`: UTF-8-safe durable record suffix budget.
- `memory.cygnet`: generated Cygnet database path.
- `run.maximum_turns`: maximum model turns in one request.
- `run.maximum_nested_requests`: maximum `history.ask` depth.
- `models.chat`: endpoint, template, tokenizer, model, context, output reserve, event bytes, and tool limit.
- `models.rerank`: endpoint, tokenizer, model, and passage tokens.
- `memory.retrieval`: token windows and semantic candidate settings.
- `host`: bounded file roots and bounded exact HTTP origins.

Initialization reads the parsed document, loads `zinc.design`, configures the final host, and requires all runtime modules before PA seals the source generation.
