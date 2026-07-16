# Install

Zinc requires Edge.js and npm.

```sh
edge bin/install.js
zn init
zn up
```

The installer builds Zinc and Circuitry, copies the built Circuitry package into Zinc, and uses npm global installation under `~/.local` by default. It does not install source-tree symlinks. Set `ZINC_INSTALL_PREFIX` to choose another npm prefix. npm creates the platform command shim.

Initialization installs `theme.kdl`, `turn.md`, and the bundled `definitions/compact.md` only when absent. Schema v8 is fresh-only; explicitly clean an older state before initialization.

```sh
edge bin/uninstall.js
```

Uninstall removes program files. Configuration, databases, packets, and logs remain.
