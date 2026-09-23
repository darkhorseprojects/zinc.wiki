# History and retrieval

Root input is the raw UTF-8 question. Without explicit coordinates, Zinc selects the actor's latest **completed durable result** as both parent and inclusive memory boundary. `parent` and `memory` may be independently selected together; `parent:null,memory:0` starts without history.

Store format `1` has runs, branches, and events. Runs own actor and tool-token budget. Branches own run, base, memory, preset, lifetime, and an optional terminal result coordinate. Events own branch, kind, text, and optional tool-token count. A durable branch becomes complete only after its terminal response succeeds. Failed or canceled branches remain auditable but never become the automatic head or normal retrieval history.

Top-level calls create durable branches. Nested `self({...})` calls create temporary branches within the caller's run. Retrieval sees completed durable actor history and the current temporary ancestry up to its attachment coordinates. Other runs cannot read those temporary events. `self.destroy(branch)` removes an actor-owned temporary branch and its descendants; no automatic cleanup occurs.

Quota counts exact chat-tokenizer tokens for accepted Lua sources and their bounded result representations. Admission is checked before Eval and on metered Store writes. Results exceeding `run.maximum_tool_result_bytes` are UTF-8 truncated with their source-call coordinate and original byte count; over-quota results become zero-token omission markers. New writes cannot make the run balance negative. Reasoning and regular responses are not charged. Nested calls share the caller's run budget; historical rows are preserved.

Chronological retrieval fits the newest visible suffix and presents it oldest-first. Semantic retrieval grounds the current question, recognizes longest known Cygnet forms, filters by attention, expands related terms, searches visible actor events, excludes chronological records, reranks candidates, and retains the highest-ranked prefix fitting an independent token budget. Grounding limits truncate rather than fail the invocation. An overlong reranker query skips semantic retrieval for that call. Trusted defaults allow up to 30,000 tokens per category, but the full rendered chat prompt plus reserved output must still fit the effective model slot.

Format `0` initializes Store version `1`; only version `1` opens. Cygnet remains format `2` with `relation-balanced-pagerank-v1`. No migration or transaction spans model, host, Eval, process, or Import work.
