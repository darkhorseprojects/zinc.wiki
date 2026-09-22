# History and retrieval

Root input is the raw UTF-8 question. Actor, root preset, quota, and optional coordinates come from strict opaque config.
Without coordinates, Zinc selects the latest durable response owned by the actor as both parent and inclusive memory
boundary. Configured `parent` and `memory` override that selection together; `parent: null` and `memory: 0` start without
history.

Store format `5` has runs, branches, and events. Runs own actor and budget. Branches own run, base, memory, preset, and lifetime. Events own branch, kind, text, and optional tool-token count. Logical event parents are derived from branch order and branch base.

Top-level calls create durable branches. Nested `self({...})` calls create temporary branches in the same run. Temporary retrieval sees durable actor history plus its temporary ancestry. Normal retrieval excludes temporary branches. `self.destroy(branch)` explicitly removes an actor-owned temporary branch and descendants; no automatic cleanup occurs.

Quota counts exact chat-tokenizer tokens for accepted Lua sources and their complete results. Admission is checked before Eval. Accepted results are always retained and may make the balance negative. Reasoning and regular responses are not charged. Nested calls derive the shared run from their caller event.

Chronological retrieval fits newest visible events and presents them oldest-first. Semantic retrieval uses FTS grounding, longest Cygnet forms, attention filtering, relation expansion, visible candidates, chronological exclusion, reranking, and an independent token budget.

Format `0` initializes Store format `5`; format `5` opens; every other version fails. Cygnet remains format `2` with `relation-balanced-pagerank-v1`. No migration is performed and no transaction spans model, host, Eval, process, or imported-Agent work.
