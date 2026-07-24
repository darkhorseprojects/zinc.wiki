# Agents

An Agent module returns exactly:

```text
name
ask
read
merge
discard
```

```luau
local run = agent.ask("Investigate the failure")
local answer = agent.read(run)
```

When an Agent is called during another active Run, it receives a physically separate child Database. The caller explicitly merges or discards it.

```luau
reviewer.merge(run)
-- or
reviewer.discard(run)
```

Permanent Agent modules use unique names and paths such as `agents/reviewer/reviewer.md`. Builder installs or removes their complete approved source. User is deployment identity, not an instruction overlay.

Agent performs direct Responses HTTP calls with one tool: `circuitry(document)`. Calls execute once in native output order. A Run ends only when the final provider output item is a message.
