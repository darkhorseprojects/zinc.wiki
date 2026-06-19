# Packages

Packages are directories with `zinc.pkg.yaml`.

Required identity:

```yaml
name: package-name
version: "0.1.0"
uri: git+https://example/repo.git@tag//package-name
```

`packages` records package dependencies. `surfaces` records package-owned entry points. Optional material such as `settings`, `docs`, `scripts`, and `shapes` is navigable package data.
