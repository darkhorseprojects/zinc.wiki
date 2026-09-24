# Zinc

Zinc is a Portable Agents package with actor-isolated durable history, Cygnet retrieval, configured Lua capabilities, concurrent tools, temporary nested branches, and Store-backed tool-token quotas.

The tracked PA source is `package/`, with `package/zinc.md` as its sole entry. CI assembles locked Lua and SQLite dependencies into `dist/zinc/package/`, alongside release-root `ac.yaml`, model configuration, and Cygnet data; releases install that layout as the Zinc directory. Preset Markdown supplies operational prompt text. Preset Lua supplies configured whitelists, exact Lua signatures, adapters, and implementations. Runtime ownership is divided under `package/src/`.

- [Configuration](Configuration)
- [Models](Models)
- [History and Retrieval](History-and-Retrieval)
- [Development](Development)
