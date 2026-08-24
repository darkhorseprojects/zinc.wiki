# Zinc

Zinc is a Portable Agents package with flat durable results and episodic conversational retrieval. Portable Agents owns
Lua authority, package loading, and worker framing. Zinc owns the streamed item loop, generated `_ENV`, package-local
persistence, chronological and semantic context lanes, literal FTS grounding, direct Cygnet graph expansion,
immutable-anchor Nemotron ranking, and registered host policy. The caller owns deadlines and process supervision.

Generated Lua discovers capabilities through native `package.loaded` and loads them through native `require`. Zinc does
not contain Connector-specific capability names.

- [[Design]]
- [[Host]]
- [[Retrieval]]
- [[Results]]
- [[Development]]
