# Packages

Packages are directories with `zinc.pkg.yaml`.

Required identity:

```yaml
name: package-name
version: "0.1.0"
uri: git+https://example/repo.git@tag//package-name

neighbors:
  other-package: "0.1.0"
```

`neighbors` records package relationships for local inspection. Zinc never installs or updates neighbors automatically. `surfaces` records package-owned entry points. Optional material such as `settings`, `docs`, `scripts`, and `shapes` is navigable package data.
