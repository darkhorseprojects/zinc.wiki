# Install

Zinc separates package files from editable user files. There is no Python runtime, virtual environment, or dependency install step — `zn.js` and the web server are Bun/TypeScript throughout, and the only store engine is `@tursodatabase/database`.

```bash
bun bin/install.js
```

The installer installs root and web dependencies, builds the web app (`vite build` for the client, `bun build` for the server), copies `zn.js` and the built web assets into `~/.local/lib/zinc`, and symlinks `~/.local/bin/zn` to it.

Initialize the default home/store/config:

```bash
zn init
```

Project-local setup:

```bash
zn here
ZINC_CONFIG="$PWD/.zinc/config.kdl" zn up
```

`zn init` and `zn here` initialize store/config/home only — they don't build or install anything. Run `bun bin/install.js` once before either.
