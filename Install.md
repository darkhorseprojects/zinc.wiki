# Install

Zinc separates package files from editable user files.

Package files contain the `zn` executable, web app assets, and default templates. The Zinc home contains `config.kdl`, `zinc.db`, and the editable `agent/` directory.

```bash
python3 bin/install.py
```

The installer builds/copies the bundled web app, installs `zn`, copies default agent templates, creates `agent/.venv`, installs `agent/requirements.txt`, and rewrites default `.py` shebangs to the venv Python.

Initialize the default home/store/config:

```bash
zn init
```

Project-local setup:

```bash
zn here
ZINC_CONFIG="$PWD/.zinc/config.kdl" zn up
```

`zn init` and `zn here` initialize store/config/home. They do not install dependencies; install does that.
