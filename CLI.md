# CLI

```bash
zn init [--config PATH]
zn here
zn up
zn down
zn logs [--lines N]
zn status
zn stores
zn packet read --packet ID [--config PATH]
zn thread list [--config PATH]
zn thread read --thread ID [--config PATH]
zn clean [--global] [--all]
```

`zn init` creates the cross-platform editable Zinc home, store, and config. `zn here` creates project-local store/config in `./.zinc`.

`zn up`, `zn down`, `zn logs`, and `zn status` manage the bundled Zinc web app for the active config. `zn up` starts the app and writes `web.pid` and `web.log` under `zinc-dir`. `zn down` stops that pid. `zn logs` prints the log. `zn status` reports whether the pid is running.

`zn stores` lists the known store files from `stores.jsonl`.

`zn packet read` and `zn thread list`/`read` open the configured store with `@tursodatabase/database` and print exact data — packet bytes as-is, thread rows as `id\ttitle\tupdated`.

`zn clean` removes the local `.zinc` directory (default), the global Zinc home (`--global`), or everything including the installed binary (`--all`).
