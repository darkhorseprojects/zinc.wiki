# Development

Zinc's sole entry is `package/zinc.md`. `entry.lua`, `run.lua`, `model.lua`, `store.lua`, and `memory.lua` own the external boundary, execution, model protocol, durability, and retrieval respectively.

```sh
python3 tools/format_fences.py
lx --lua-version 5.5 fmt --backend stylua --path package/src
CFLAGS=-DSQLITE_ENABLE_FTS5 lx --lua-version 5.5 --max-jobs 1 build
agent check package zinc
lx --lua-version 5.5 lua tools/retrieval_smoke.lua
```

Portable Agents is pinned to `d95476b7638480108175cd1b9026ee02559c1714` and must be built with `-Dsystem-lua=true`. Zinc uses native Eval values and per-source parallel diagnostics.

Qualification covers exact prompts and whitelists, strict config, normalized Store ownership, actor isolation, independent coordinates, temporary branch ancestry and destruction, downgrade-only nested calls, concurrent Eval, exact tool-token quota, native Lua capabilities, Imports, model normalization, Cygnet retrieval, performance, and release closure.
