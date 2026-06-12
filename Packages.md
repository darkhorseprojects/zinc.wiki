# Packages

Zinc packages are local bundles of named assets.

## Manifest

```yaml
name: browser
version: "0.6.1"
about: Browser-backed assets.

assets:
  search-web: shapes/search-web.circuitry.yaml
  harness: bin/browser-harness
  readme: docs/README.md

scripts:
  setup:
    linux: scripts/setup
    macos: scripts/setup
  check:
    linux: scripts/check
    macos: scripts/check
  remove:
    linux: scripts/remove
    macos: scripts/remove
```

## Asset references

Authored YAML uses `alias.asset`.

```yaml
zinc:
  packages:
    browser: browser@0.6.1

uses:
  search:
    shape: browser.search-web
```

Model config uses the same reference style.

```yaml
models:
  default: local
  local:
    adapter: browser.harness
```

## Soft dependencies

```yaml
soft_dependencies:
  browser: browser-tools@0.1.0
```

Zinc reports soft dependencies during package inspect and install. References to missing soft dependencies fail when used.
