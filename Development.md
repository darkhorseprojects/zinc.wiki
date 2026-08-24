# Development

Zinc uses Moonstone 0.4.1 and Lua 5.5. Portable Agents 1.0.0 must be built in the sibling `../portable-agents` checkout. Moonstone owns Zinc's runtime modules, native builds, test tools, lock, and Ballad release graph.

```sh
moon sync --locked
moon run format-check
moon run lint
moon run test
moon run benchmark
moon run agent-check
moon run release
moon run integration
```

The Lua suite covers Store and actor-qualified FTS, concurrent writers, semantic bounds, direct Cygnet expansion, SSE framing, model protocols, retrieval packing, generated-state isolation, Host path and process policy, and package-local dependency activation. A real Cygnet benchmark must stay below 4 ms median for representative expansion. Live model qualification is separate because Zinc neither starts nor downloads model services.

## Cygnet

`tools/cygnet_index.lua` deterministically derives `data/cygnet-index.db` from the pinned read-only `data/cygnet.db`:

```sh
moon run build-cygnet -- \
  data/cygnet.db data/cygnet-index.db \
  aae2cdb1418c1435558584a91181e1cb94459f2506c16f2be4b00e81428deaff
```

The sidecar records the Cygnet source identity, relation-balanced concept mass, language normalization, vocabulary counts, and maximum form lengths. `src.cygnet` verifies the identity and performs request-time matching and graph expansion directly in Lua.

## Distribution

`partiture.lua` includes immutable Zinc source, both Cygnet databases, and only the runtime Lua modules Zinc imports. It rejects runtime state by construction: `store/`, SQLite WAL/SHM files, Moonstone state, test tools, and checkout metadata are absent. `moon run release` writes the deterministic Linux archive and `SHA256SUMS`; `moon run integration` runs that package with Portable Agents, a temporary package directory, invalid ambient Lua paths, and a Lua HTTP fixture.

Native Windows support remains blocked until Moonstone, Lua 5.5, Portable Agents, Lua-cURL, LuaSQLite3, and luv pass together on Windows.
