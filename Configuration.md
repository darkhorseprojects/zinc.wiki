# Configuration

`zn init` and `zn here` create `config.kdl` and `theme.kdl` together.

```kdl
store "zinc.db"
turn "turn.md"
theme "theme.kdl"
url "localhost"
port 5173
author "anonymous"
completions-url "http://127.0.0.1:30000/v1/responses"
parallel 4
context-tokens 32768
compact-at 80
raw-context-bytes 8192
packet-overflow-bytes 65536
shell "sh"
allowlist { git; rg; find; zn }
```

Relative store, turn, and theme paths resolve from the config directory. `author` is an unverified local description used for human packet writes. The browser cannot override it. `agent` and `system` are reserved.

The theme file is strict KDL:

```kdl
theme {
  background "#090d12"
  surface "#0e1520"
  text "#e4e9ef"
  muted "#73808d"
  accent "#5d8dff"
  positive "#86efac"
  negative "#fca5a5"
  warning "#fbbf24"
  info "#7dd3fc"
  violet "#c4b5fd"
}
```

Every field is required. Unknown, duplicate, missing, and non-hex colors fail startup. Browser borders, glass, syntax colors, diffs, tags, and focus states derive from this palette.

`compact-at` is an integer percentage from 1 to 100. `raw-context-bytes` is a hard complete-occurrence window. `packet-overflow-bytes` controls when packet bytes move to validated side files.
