# Examples

## Initialize editable Zinc home

```bash
python3 bin/install.py
zn init
zn up
```

This creates:

```text
config.kdl
zinc.db
agent/turn.md
agent/openai-responses.py
agent/shell.py
```

## Project-local Zinc

```bash
zn here
ZINC_CONFIG="$PWD/.zinc/config.kdl" zn up
```

Edit `.zinc/agent/turn.md` or replace source processes in `.zinc/agent/` for that project.

## Returned Circuitry that uses shell.py

A source process can return:

```kdl
circuitry "0.10.0"

inspect source="$python" {
  in {
    args "./shell.py"
    stdin {
      cmd "git status --short"
      cwd $cwd
    }
  }
  out {
    output $output
    stderr $stderr
    code $code
    shell $shell
  }
}
```

Zinc runs it because it was returned as `circuitry`; `shell.py` is not called otherwise. The configured `python` path points at the installer-created environment for default Python source processes.
