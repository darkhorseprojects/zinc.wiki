# Zinc

Zinc is a persistent local Agent implemented as a Portable Agents package. Portable Agents owns Markdown/Lua execution, module authority, allocator limits, worker deadlines, and package validation. Zinc owns durable Runs, hybrid Memory, the llama.cpp completion and tool loop, delegated Environment policy, Builder guidance, and final Discord-safe output.

## Principles

- Every request, provider output, tool result, merge, and final result is an immutable Slice.
- Memory is selected completed history, isolated by actor and Run snapshot.
- The complete active Run drives retrieval after each nonterminal iteration.
- Generated work is evaluated within Portable Agents via `run_lua`.
- Files, HTTP, and shell are explicit delegated capabilities, not an OS sandbox.
- Only the final validated normal provider message is public.
- Dependencies and models are provisioned separately and never downloaded at runtime.

## Map

- [Runs and Slices](Runs-and-Slices)
- [Memory](Memory)
- [Environment](Environment)
- [Builder](Builder)
- [Development](Development)
