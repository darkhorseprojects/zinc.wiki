# Results

Zinc commits every completed request, assistant action, tool result/error, and response as an individual chronological record:

```sql
CREATE TABLE results(
    id INTEGER PRIMARY KEY,
    actor TEXT NOT NULL,
    start INTEGER NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('user','assistant','tool')),
    text TEXT NOT NULL CHECK(length(text) > 0),
    UNIQUE(id,actor),
    FOREIGN KEY(start,actor) REFERENCES results(id,actor),
    CHECK((role='user' AND id=start) OR (role<>'user' AND id<>start))
) STRICT;
```

`start` is the request record ID that began one execution. Historical reads require the same actor and `id < start`. There are no parent links, snapshots, terminal statuses, trees, merged children, or discarded children.

Generated Lua receives `results.read(id)`, `results.around(id)`, and `results.ask(request)`. The `results` module is scoped to one generated-tool invocation. A nested generated tool temporarily installs its own scope and restores the caller's scope before returning or failing. A nested request is ordinary durable work. Its completed records remain even if its caller later fails.

Reasoning, responses, tool calls, and tool results may stream provisionally. Completion order for each item is: finish the item, retain its configured valid UTF-8 tail, atomically insert canonical and FTS state, then expose its completion event. Unfinished work is absent. Later failure cannot erase earlier records. A response as the last completed turn item finishes the request; reasoning or a tool call as the last item continues it.

`max_stored_record_bytes` applies independently to every stored request or result. Active current-execution messages retain their complete in-memory values.
