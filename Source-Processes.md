# Source Processes

Zinc source processes are Circuitry source entries in the configured turn or in returned Circuitry. There is no default script bundle — the default turn has exactly two source entries, both handled natively by Circuitry:

```text
$completions   HTTP endpoint (Circuitry's built-in HTTP/SSE support), no sidecar script
$shell         any executable; the default turn seeds it from config, gated by the host allowlist
```

Circuitry starts a source entry's resolved `source` as the executable, with the entry's positional KDL arguments as argv (each becomes one argv element; refs resolve individually and are never re-split). `in` is stdin only — object `in` serializes to KDL, string `in` sends raw bytes with `$`/`@` refs substituted inline. Captured stdout is coerced: JSON first, then KDL or YAML (whichever the text's shape actually looks like), else the raw string.

A returned-circuitry shell command looks like:

```kdl
circuitry "0.10.0"
run source="$shell" "-c" "git status --short"
```

Zinc does not add a command grammar around this. Circuitry names the executable path that should run; the host only intercepts calls to the configured `$shell` to check the command head against `allowlist`.

Source processes read their own config. OS permissions decide what they can access. Zinc records their stdout/stderr observations and the AdvanceResult entries Circuitry returns.
