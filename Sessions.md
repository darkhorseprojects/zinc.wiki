# Sessions

Zinc stores conversations as project-local JSONL transcripts.

```text
.zinc/sessions/<id>.jsonl
.zinc/sessions/last
```

Sessions are runtime storage. They are not a hand-authored format.

## What a session contains

A session records:

- user messages
- assistant messages
- tool calls
- tool results
- model ids
- reasoning text when returned by the provider
- compaction and recovery records
- provider usage when available

The transcript lets Zinc replay recent context, recover from compaction, and continue a previous conversation.

## Continuing a session

Continue the last session:

```bash
zn --continue "next request"
```

Use a specific session id:

```bash
zn --session <id> "next request"
```

## Replay

For an interactive root model resource, Zinc replays bounded session context into the model call.

Replay limits come from runtime config. They prevent old sessions from growing unbounded into every request.

## Compaction

Compaction runs through a configured graph when replay context crosses a threshold of the selected model's configured `context_window`.

The stock compaction graph summarizes older context. Zinc then keeps the summary and newer messages rather than replaying everything.

## Recovery

Recovery uses stored session data and recovery graphs to reconstruct useful context after compaction or continuation.

## Runtime URIs

Session data is available through runtime URI schemes when `read` is available:

```text
session:current
session:compaction
sessions:index
sessions:dir
session:current:messages:<index>
session:current:tools:<tool-call-id>
```

These are read interfaces. Do not edit session JSONL by hand unless you are intentionally repairing local runtime data.
