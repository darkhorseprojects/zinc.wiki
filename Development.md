# Development

Build Portable Agents with Rust 1.97.1 and provision Lua 5.5.0. Lua module versions are declared in `zinc-dev-1.0-1.rockspec` and fixed by `luarocks.lock`. LuaSQLite3 0.9.7 is fetched from its hash-pinned official archive and dynamically linked to system SQLite; the old bundled SQLite build is not used.

```sh
python tools/install_lsqlite3.py
luarocks --lua-version=5.5 make --only-deps zinc-dev-1.0-1.rockspec
python tools/check.py
```

The deterministic suite covers flat Store/FTS commits, UTF-8 retention, schema rejection, start-anchored traversal,
concurrent IDs, item durability, later failure, generated-state isolation, nested requests, direct canonical Cygnet
verification, raw literal preservation, runtime structural form attention, all-sense expansion, longest forms, typed
relation direction, exhaustive semantic depths, bounded proposal concurrency, two-lane packing, one-pass
immutable-anchor retrieval, host policy, SSE, model protocols, and real worker integration.

## Cygnet

Run the production proposal service against the pinned official source:

```sh
python tools/proposals.py --cygnet /runtime/cygnet.db --port 8002 --concurrency 1 --maximum-request-bytes 1048576
```

The service verifies Cygnet, computes relation-balanced structural mass and language normalization at startup, then
calculates matched-form attention and typed expansion directly from the read-only source for each request. It writes no
projection or manifest. A `.db.gz` source is decompressed into a temporary directory for the process lifetime.

## Live models

Start the Cygnet proposal service, pinned Nemotron through vLLM with `tools/nemotron-rerank.jinja`, and official
llama.cpp chat. Then run:

```sh
ZINC_MODELS=1 python tools/check.py --models
python tools/check_models.py
```

Zinc prescribes no GPU fraction, layer split, automatic download, or benchmark environment.
