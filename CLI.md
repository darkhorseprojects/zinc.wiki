# CLI

```bash
zn init [--home DIR] [--store PATH] [--config PATH]
zn here
zn up
zn down
zn logs [--lines N]
zn status
zn packet read --packet ID [--store PATH] [--range A:B]
zn thread list [--store PATH]
zn thread read --thread ID [--store PATH]
```

`zn init` creates the cross-platform editable Zinc home, store, and config.

`zn here` creates project-local store/config in `./.zinc`.

`zn up`, `zn down`, `zn logs`, and `zn status` manage the bundled Zinc web app for the active config. `zn up` starts the app and writes `web.pid` and `web.log` under `zinc-dir`. `zn down` stops that pid. `zn logs` prints the log. `zn status` reports whether the pid is running.

`zn packet read` prints exact packet bytes. If the database row holds an overflow pointer, it reads the pointed file before applying `--range`.

`zn thread list` and `zn thread read` inspect stored threads.
