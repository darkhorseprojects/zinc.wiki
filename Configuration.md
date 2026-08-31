# Configuration

`zinc.md` owns operator configuration.

- `store`: `false` for temporary execution or a package-relative SQLite path.
- `max_stored_record_bytes`: UTF-8-safe durable-record suffix budget.
- `cygnet`: package-relative generated Cygnet database.
- `models.chat`: endpoint, template, tokenizer, model, context, output reserve, and parallel tools.
- `models.rerank`: endpoint, tokenizer, model, and passage tokens.
- `retrieval`: independent token windows and semantic candidate settings.
- `host`: file roots, HTTP origins, selected variables, and fixed commands.

Package initialization reads its parsed document from `pa.markdown()`, configures `pa.host`, initializes `zinc.internal.*`, loads public `zinc.design` and `zinc.history`, and returns the entry function. There is no trust list.
