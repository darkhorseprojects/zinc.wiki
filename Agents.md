# Agents

Zinc exposes exactly five fields when imported:

```text
name
ask
read
merge
discard
```

`ask(request, actor?)` creates a durable Run and returns an execution-local opaque reference. `read(reference)` returns its completed result. A reference belongs to the Agent table that created it.

The actor is resolved in this order:

```text
explicit ask or invocation actor
user.md username
```

Zinc stores that value unchanged in `runs.actor`. It does not add transport prefixes or maintain a separate person, channel, workspace, or conversation identity.

## Direct entry

When `agent.md` is Circuitry's entry, stdin is the request and the first trailing argument is the optional actor. This lets an interface invoke the installed Agent without a launcher document:

```sh
printf 'Check the build.' | circuitry run --seal "$agent_dir" "$agent_dir/zinc.md" -- actor-42
```

When another catalog module imports `@zinc`, `input` is `nil`, so the module returns the five-field API instead.

## Child Runs

Calling an Agent while another Run is active creates a child row in the same database. The child inherits its parent's actor unless the call supplies one.

```lua
local run = reviewer.ask("Check this patch")
local result = reviewer.read(run)
reviewer.merge(run) -- or reviewer.discard(run)
```

Only the active parent may settle its child. Merge changes the child status to `merged` and adds a merge Slice to the parent. Discard deletes the child's Slices and spill files, then leaves a durable `discarded` Run row. Unsettled children are discarded when their parent finishes or fails.

## Provider loop

A Run starts with a request Slice. Each turn builds bounded context, calls the Responses-compatible provider, stores the response, and links that response to the selected context with Trails. Function calls execute in output order as anonymous Circuitry documents. Their outputs become Slices and the next provider request continues from them.

The Run completes when the final provider output item is a message. Output text becomes the Run result; other response shapes remain structured values.
