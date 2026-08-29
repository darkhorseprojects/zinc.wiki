# Results and retrieval

Temporary and durable requests share one continuation loop. Persistence changes commits, not termination.

Durable mode stores actor-qualified chronological records with globally increasing IDs. A completion event is exposed only after its record commits. A failed or interrupted turn emits no terminal event and does not erase earlier completed work.

Retrieval has two independent LFM-token budgets:

- up to 32,768 tokens of newest chronological records;
- up to 32,768 tokens of older semantic records.

Semantic retrieval grounds the request with SQLite FTS5, expands accepted forms through the self-contained Cygnet graph, searches older actor results, and reranks bounded passages. Recent records are excluded from semantic candidates. Records remain whole and retrieved text is presented as untrusted historical context.

The final chat template and tool schema are tokenized before inference. Generation receives all context capacity left after the prompt, provided at least 4K tokens remain. A larger complete prompt fails before inference rather than being silently truncated.

Generated durable tools receive `results.read(id)`, `results.around(id)`, and `results.ask(request)`. IDs must belong to the same actor and precede the active request. Temporary tools receive no results module.
