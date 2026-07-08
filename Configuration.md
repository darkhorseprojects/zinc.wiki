# Configuration

Zinc config is KDL, parsed with the same `kdljs` library Circuitry uses.

```kdl
store "/path/to/zinc.db"
turn "/path/to/agent/turn.md"
zinc-dir "/path/to/zinc-home"
raw-context-bytes 8192
packet-overflow-bytes 65536
completions-url "https://api.openai.com/v1/chat/completions"
shell "sh"

allowlist {
  git
  ls
  grep
  zn
  danger {
    rm
    mv
  }
}
```

`turn` points at the editable Circuitry turn document. `zn init` writes it as `turn.md` in `zinc-dir`.

`shell` is the executable the default turn seeds into Circuitry as `$shell`. It defaults to `sh` on Linux/macOS and `pwsh` on Windows; there is no Python interpreter to configure.

`allowlist` gates only the configured `$shell`: a returned-circuitry entry whose source resolves to `$shell` has its command head (the argument after `-c`) checked against this list before it spawns. Nested blocks (like `danger`) are flattened — every leaf name is a permitted command head. An empty or absent allowlist permits everything. The turn's own declared sources, HTTP endpoints, and nested Circuitry documents are never gated.

`raw-context-bytes`: byte budget for the raw tail section and head packet refs in assembled context.

`packet-overflow-bytes`: maximum packet size stored inline in the store. Larger packets are written to an OS temp file; the packet row stores a tail and a pointer.

`zn up`, `zn down`, `zn logs`, and `zn status` manage the bundled Zinc web app using `web.pid` and `web.log` in the Zinc home.

Default homes:

```text
Linux:   ${XDG_CONFIG_HOME:-~/.config}/zinc
macOS:   ~/Library/Application Support/Zinc
Windows: %APPDATA%\Zinc
```

`zn here` creates project-local store/config in `./.zinc`.

## Known stores

`zn` and the web UI both track which store files exist in `stores.jsonl` under `zinc-dir` — a flat, append-only list of `{"path","name"}` lines, not a database. The packets/threads themselves always live in a `@tursodatabase/database` store file (the one engine used everywhere: CLI, server, and store).
