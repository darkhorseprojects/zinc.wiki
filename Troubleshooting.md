# Troubleshooting

## Host does not start

```sh
zn status
zn logs
edge --version
```

Check that `config.kdl`, `turn.md`, the configured shell, and completion URL exist.

## `[DONE]` is not valid JSON

The configured completion endpoint emits a provider sentinel. Use an endpoint that emits only codec-valid SSE data and closes the response at completion. Zinc and Circuitry do not interpret provider sentinels.

## Unsupported store schema

Zinc performs no migration. Use the appropriate explicit `zn clean --here` or `zn clean --user`, then initialize fresh schema v8 state.

## Save conflict

Another client committed a newer visual revision. Zinc preserves the dirty local document and does not merge it. Reload or copy the local work into the current document.

## Compact event does not resolve

Inspect `zn logs`, `turn.md`, and `definitions/compact.md`. The compaction result must classify every current context occurrence exactly once and in order. Keep/drop take one source; summaries take adjacent sources and non-empty Markdown.

## Packet overflow mismatch

Restore the named packet file from backup. Zinc refuses data whose size or retained tail differs.

## Native database load failure

Reinstall on the target machine so npm installs the matching Turso native dependency.
