# Troubleshooting

## No response appears

Check the turn output packets. The turn's `out` block must bind at least one of:

```text
reasoning
response
circuitry
```

A step ending with only `reasoning` keeps looping (by design). Zinc looks at the last terminal binding in source-output order, not at the order of fields in `out {}`. Check `agent/turn.md` declares `circuitry ?circuitry` alongside `response`/`reasoning`, or the returned-circuitry path can never be recognized.

## Shell command rejected

```text
command 'rm' is not in the allowlist. Allowed: git, ls, grep, zn, npm, rm, mv
```

This means a returned-circuitry entry resolved its `source` to the configured `$shell`, and the first argument after `-c` didn't match a name in `allowlist` (config.kdl). The turn's own declared sources are never gated this way — only calls to `$shell` itself are checked.

## Web app does not start

Run `bun bin/install.js` again so the bundled web app is rebuilt and copied, then use `zn up` for the active config. Check `zn logs` for the server's own startup error.
