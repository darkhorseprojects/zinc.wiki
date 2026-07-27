# Development

Use sibling Circuitry and Zinc checkouts. Zinc's runtime dependencies must be installed for Lua 5.5:

```text
lsqlite3       0.9.6
LuaFileSystem  1.9.0
Lua-cURLv3     0.3.13
dkjson         2.10-1
```

Circuitry itself requires Zig 0.16.0, Lua 5.5.0, and system cmark-gfm.

```sh
cd circuitry
zig build test
zig build -Doptimize=ReleaseSmall

cd ../zinc
export CIRCUITRY=../circuitry/zig-out/bin/circuitry
for suite in database environment run lifecycle provider; do
  python3 "test/$suite.py"
done
python3 bench/database.py
```

The five independent suites cover WAL persistence, FTS and Trail recall, spill files, both exact errors, Environment path and command policy, anonymous open tools, private Database authority, opaque actors, child merge/discard, failure cleanup, direct entry invocation, request continuation, and the exact public API.

The benchmark times 1,000 Slice appends and one Porter query inside a single Lua process.

## Fixed module tree

```text
agent.md
core/run.md
core/database.md
core/env.md
core/builder.md
```

These are Zinc's only executable Markdown modules. Each handwritten file stays at or below 300 physical lines. Their executable Teal stays below 670 nonblank lines in total, and each production function stays at or below 40 meaningful lines.

`user.example.md` is a profile template, not an executable module. Copy it to the installed Agent's `state/user.md`. Tests create temporary installed Agents and never write deployment state into the source checkout.

Zinc does not vendor its Lua libraries. CI installs the pinned upstream versions, builds Circuitry, and runs the same five suites.
