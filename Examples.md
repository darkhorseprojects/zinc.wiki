# Examples

## Initialize editable Zinc home

```bash
bun bin/install.js
zn init
zn up
```

This creates:

```text
config.kdl
zinc.db
stores.jsonl
turn.md
```

## Project-local Zinc

```bash
zn here
ZINC_CONFIG="$PWD/.zinc/config.kdl" zn up
```

Edit `.zinc/turn.md` for that project.

## Returned Circuitry that runs a shell command

A source process (or the model, via the configured completions source) can return:

```kdl
circuitry "0.10.0"
run source="$shell" "-c" "git status --short"
```

Zinc runs it because it was returned as `circuitry`; the command only executes because `source` resolves to `$shell` and the returned document was handed to `advance()`. The command head (`git`) is checked against `allowlist` before spawning.
