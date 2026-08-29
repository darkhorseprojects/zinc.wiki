# Results and retrieval

Temporary and durable requests share one continuation loop. Persistence changes commits, not termination.

Durable mode stores actor-qualified chronological records with globally increasing IDs. A completion event is exposed only after its record commits. A failed or interrupted turn emits no terminal event and does not erase earlier completed work.

Retrieval builds a bounded recent window, grounds the request with SQLite FTS5, expands accepted forms through the self-contained Cygnet graph, searches older actor results, and reranks bounded passages.

Generated durable tools receive `results.read(id)`, `results.around(id)`, and `results.ask(request)`. IDs must belong to the same actor and precede the active request. Temporary tools receive no results module.
