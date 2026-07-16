# CLI

```text
zn init [--config PATH]       initialize user state
zn here                       initialize ./.zinc
zn clean [--here]             remove ./.zinc (default)
zn clean --user               remove selected user state
zn clean --thread ID          remove a thread and collect unreachable packets
zn clean --packet ID          remove one unretained packet
zn up | down | status         control the host
zn logs [--lines N]           read host logs
zn stores                     list registered stores
zn thread list                list current threads
zn packet read --packet ID [--from N] [--to N]    write full bytes or a half-open structural range
```

For commands other than `clean`, `--config PATH` selects a config file. Bare `zn clean` is identical to `zn clean --here`; `--user` replaces the old cleanup `--config` target and uses `ZINC_CONFIG` or the default user config. Thread and packet cleanup use that selected user config and remain explicit targets. State cleanup stops the host and preserves external stores. Thread cleanup traces both visual and context heads. Packet cleanup refuses either current head, body references, and source-lineage references. Redirected output contains no ANSI styling. Packet reads write bytes directly.
