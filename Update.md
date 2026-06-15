# Update

Zinc can check for and apply updates to itself.

```bash
zn update --check
zn update
```

## Why this design exists

Zinc is a small core. Self-update keeps installation and maintenance simple without requiring package managers to understand Zinc internals.

## Design reason

Update behavior belongs to Zinc because it changes the Zinc binary. Package behavior belongs to packages.
