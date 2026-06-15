# Manifest Navigation

Zinc reads package manifests and package files through `zinc://` paths.

## Package facts

```bash
zn read zinc://packages
```

## Manifest paths

```bash
zn read zinc://packages/openai-responses/manifest/software/responses
```

This reads the manifest node at `software.responses`.

## File paths

```bash
zn read zinc://packages/openai-responses/files/software/responses.py
```

This reads the file from the installed package root.

## Boundary note

Zinc records the package root and manifest facts. Files are read from the package when requested.
