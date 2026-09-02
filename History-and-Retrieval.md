# History and retrieval

`require("zinc.history")` is actor- and request-bound. `read`, `around`, and nested `ask` cannot select another actor or read records at/after the current request start. One optional model-call counter is shared by root and nested asks.

Requests, reasoning, responses, calls, and tool outputs commit before their completion events. When `maximum_record_bytes` is supplied, oversized records retain a valid UTF-8 suffix; otherwise Zinc does not truncate. Prepared statements finalize on success and failure.

Retrieval combines newest chronological records with older semantic candidates. Chronological row and token maxima are independent. Semantic token, term, grounding-token, exact-form, and candidate maxima are independently optional. Missing fields use unbounded SQL/query behavior at Zinc’s layer. SQLite FTS grounds terms, Cygnet expands concepts, and the reranker orders candidates sequentially. Retrieved records remain untrusted context.
