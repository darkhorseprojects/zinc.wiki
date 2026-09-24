# Development

Zinc's sole entry is `package/zinc.md`. `entry.lua`, `run.lua`, `model.lua`, `store.lua`, and `memory.lua` own the
external boundary, execution, model protocol, durability, and retrieval respectively.

```sh
python3 tools/format_fences.py
lx --lua-version 5.5 fmt --backend stylua --path package/src
CFLAGS=-DSQLITE_ENABLE_FTS5 lx --lua-version 5.5 --max-jobs 1 build --only-deps
agent check package zinc
```

The source check compiles tracked modules; CI's Package step assembles and checks the full `dist/zinc/` release, including root-level `ac.yaml`, Cygnet data, locked Lua modules, and SQLite under `package/native/`. The same inline shell commands can be run locally when a complete Image is needed. Portable Agents must be built with ABI-compatible dynamic Lua 5.5 through `-Dsystem-lua=true`. Zinc requires protocol
1, package-relative native module discovery, native `require()` Imports, `pa.log`/`pa.emit(bytes, "append")`, and bounded `pa.http` callbacks. Root input is a raw UTF-8 question, or a bounded image envelope from Connector. Root output and streamed content/reasoning are Markdown; an empty emission marks each completed assistant model turn. Operator stage logs carry sizes/timings, never prompt text.
Direct final-only calls remain valid because emissions are disabled by `Agent.call`.

The tracked `ac.yaml` defines the Connector policy. Run `agc connect .`, add a member, channel, or guild route, and start
the model router with `llama-server --models-preset models.ini --port 8000`. Connector supplies the configured Discord
Import and policy-allow-listed opaque config overlays. Zinc derives automatic continuation from the latest completed durable result owned by its
configured actor; explicit `parent` and `memory` config fields override it. No Lua loader variables are needed: pure Lua dependencies live in the PA Image and SQLite in `package/native/`.

Qualification covers exact prompts and whitelists, strict config, normalized Store ownership, actor isolation,
independent coordinates, temporary branch ancestry and destruction, downgrade-only nested calls, concurrent Eval,
nonnegative tool-token quota and bounded result markers, native Lua capabilities, Imports, incremental Markdown ordering, SSE model/tool reconstruction, Cygnet retrieval, first-delta performance, and release closure. Use cloned Stores and local fake Discord REST; no live Discord calls are needed to qualify these paths.
