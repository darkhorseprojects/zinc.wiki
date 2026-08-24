# Results

Zinc creates `store/zinc.db` beneath `package.directory` on first use. One database holds every actor while actor surrogate keys isolate chronology and FTS:

```sql
CREATE TABLE actors(
    id INTEGER PRIMARY KEY,
    identity TEXT NOT NULL UNIQUE
) STRICT;

CREATE TABLE results(
    id INTEGER PRIMARY KEY,
    actor_id INTEGER NOT NULL REFERENCES actors(id),
    start INTEGER NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('user','assistant','tool')),
    text TEXT NOT NULL CHECK(length(text) > 0),
    UNIQUE(actor_id,id),
    FOREIGN KEY(actor_id,start) REFERENCES results(actor_id,id),
    CHECK((role='user' AND id=start) OR (role<>'user' AND id<>start))
) STRICT;
```

`result_fts` stores unindexed `actor_id` and `id` beside indexed text. Every search predicate includes the actor surrogate. Record IDs remain globally chronological, but historical reads require the same actor and `id < start`.

Generated Lua receives `results.read(id)`, `results.around(id)`, and `results.ask(request)`. `results` exists only for one generated-tool invocation. A nested request installs its own scope, then restores the caller's scope whether it returns or fails. Nested records remain durable if their caller later fails.

Zinc commits every completed request, assistant action, tool result, and response independently. It retains a valid UTF-8 tail within `max_stored_record_bytes`, inserts canonical and FTS state in one transaction, then emits the completion event. Unfinished work is absent. A later failure does not remove earlier commits.
