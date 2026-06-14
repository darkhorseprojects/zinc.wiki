# Update ↯

Zinc self-update is an external package update flow.

```bash
zn update --check
zn update
```

```text
current Zinc package
        │
        ▼
check newer package ref
        │
        ▼
install package
        │
        ▼
move Zinc head
```

`update --check` reports whether a newer Zinc package is available. `update` installs it into the global package root and moves the Zinc head to the new package.

Zinc does not reinterpret package internals during update. Package behavior stays in the package.
