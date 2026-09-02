# History and retrieval

`require("zinc.history")` is always available. In temporary turns, `read` and `around` return nil and `ask` fails. Durable operations are bound to the current actor and request start; generated code cannot select another actor.

Requests, reasoning, responses, calls, and tool outputs commit before their completion events. Oversized records retain a valid UTF-8 suffix according to `max_stored_record_bytes`. Prepared statements finalize on success and failure.

Retrieval combines a newest chronological window with older semantic candidates. SQLite FTS grounds terms, Cygnet performs bounded concept expansion, and the reranker orders bounded candidates. Both result windows use the configured model tokenizer. Retrieved records remain untrusted context.
