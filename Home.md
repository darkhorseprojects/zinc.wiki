# Zinc

Zinc is a Portable Agents package with actor-isolated durable history, Cygnet retrieval, configured Lua capabilities, concurrent tools, temporary nested branches, and Store-backed tool-token quotas.

The assembled PA release source is exactly `package/`; `package/zinc.md` is its sole entry. A source checkout stages locked Lua and SQLite dependencies into the built Image before checking it. Preset Markdown supplies operational prompt text. Preset Lua supplies configured whitelists, exact Lua signatures, adapters, and implementations. Runtime ownership is divided under `package/src/`.

- [Configuration](Configuration)
- [Models](Models)
- [History and Retrieval](History-and-Retrieval)
- [Development](Development)
