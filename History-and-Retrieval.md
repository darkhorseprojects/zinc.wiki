# History and Retrieval

`require("zinc.history")` is always available. `available()` distinguishes temporary and durable turns. Durable `read`, `around`, and nested `ask` are bound to the current actor and conversation start; generated code cannot select another actor.

Completed requests, reasoning, responses, calls, and tool outputs commit before their events. Oversized records retain a valid UTF-8 suffix according to `max_stored_record_bytes`.

Retrieval combines an independent newest chronological window with older semantic candidates. SQLite FTS grounds terms, the self-contained Cygnet database expands concepts, and the configured reranker orders candidates. Both windows use exact model tokenizer budgets. Retrieved records are untrusted context.
