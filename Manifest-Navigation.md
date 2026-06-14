# Manifest Navigation ◌

Zinc resolves package refs by walking `zinc.pkg.yaml`.

## Official term

**manifest** — the package file Zinc reads to find paths inside the package.

## ◌ Example

```text
openai-responses.software.responses
```

means:

```text
manifest key: software.responses
manifest node: software/responses.py
resolved file: <package-root>/software/responses.py
```

## ◌ Node shapes

A manifest node can be a string path:

```yaml
software:
  responses: software/responses.py
```

Or a mapping with `path`:

```yaml
software:
  responses:
    path: software/responses.py
```

## ✦ URI forms

```text
zinc://packages/<package>/manifest/<path>
zinc://packages/<package>/files/<relative/path>
```

Examples:

```bash
zn read zinc://packages/openai-responses/manifest/software/responses
zn read zinc://packages/openai-responses/files/software/responses.py
```

## ▣ What Zinc does not do

Zinc does not interpret the key name.

`software`, `settings`, `docs`, `shapes`, `commands`, `models`, and `scripts` are all just manifest paths unless a package decides otherwise.

## ✧ Read next

- [Packages](https://github.com/darkhorseprojects/zinc/wiki/Packages)
- [Package Software](https://github.com/darkhorseprojects/zinc/wiki/Package-Software)
