# Development

Zinc's sole entry is `package/zinc.md`. `entry.lua`, `run.lua`, `model.lua`, `store.lua`, and `memory.lua` own the
external boundary, execution, model protocol, durability, and retrieval respectively.

```sh
python3 tools/format_fences.py
lx --lua-version 5.5 fmt --backend stylua --path package/src
CFLAGS=-DSQLITE_ENABLE_FTS5 lx --lua-version 5.5 --max-jobs 1 build
agent check package zinc
```

Portable Agents must be built with ABI-compatible dynamic Lua 5.5 through `-Dsystem-lua=true`. Zinc requires protocol
1 and optional `pa.emit` support; CI pins commit `114e6fa5c395541e0ac2b435f38a2877c34d5cb9`. Root input is a raw UTF-8
question; root output and incremental emissions are Markdown.
Direct final-only calls remain valid because emissions are disabled by `Agent.call`.

The tracked `ac.yaml` defines the Connector policy. Run `agc connect .`, add a member, channel, or guild route, and start
the model router with `llama-server --models-preset models.ini --port 8000`. Connector supplies the configured Discord
Import and opaque config overlays. Zinc derives automatic continuation from the latest durable response owned by its
configured actor; explicit `parent` and `memory` config fields override it.

Qualification covers exact prompts and whitelists, strict config, normalized Store ownership, actor isolation,
independent coordinates, temporary branch ancestry and destruction, downgrade-only nested calls, concurrent Eval,
exact tool-token quota, native Lua capabilities, Imports, incremental Markdown ordering, model normalization, Cygnet
retrieval, performance, and release closure.
