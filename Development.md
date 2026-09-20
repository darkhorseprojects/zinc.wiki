# Development

Zinc's sole entry is `package/zinc.md`. `entry.lua`, `run.lua`, `model.lua`, `store.lua`, and `memory.lua` own the external boundary, execution, model protocol, durability, and retrieval respectively.

```sh
python3 tools/format_fences.py
lx --lua-version 5.5 fmt --backend stylua --path package/src
CFLAGS=-DSQLITE_ENABLE_FTS5 lx --lua-version 5.5 --max-jobs 1 build
agent check package zinc
```

Portable Agents is pinned to `ea725058da73783a168923a41920927b7f5df9c5` and must be built with `-Dsystem-lua=true`. Zinc uses native Eval values and per-source parallel diagnostics.

Qualification covers exact prompts and whitelists, strict config, normalized Store ownership, actor isolation, independent coordinates, temporary branch ancestry and destruction, downgrade-only nested calls, concurrent Eval, exact tool-token quota, native Lua capabilities, Imports, model normalization, Cygnet retrieval, performance, and release closure.
