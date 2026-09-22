# Configuration

`package/zinc.md` owns model, Store, retrieval, quota, and runtime configuration. `package/presets/{unsafe,safe,no-host}.md` own operational instructions and capability definitions.

Opaque config is strict UTF-8 JSON:

```json
{
  "version": 1,
  "actor": "account:42",
  "preset": "safe",
  "quota": null,
  "imports": {}
}
```

These five fields are required and unknown fields fail. `quota` is `null` for the package default or a positive per-run
override. Optional `parent` and `memory` fields must be supplied together; they select explicit actor-owned coordinates
for one call. Without them, Zinc continues from the actor's latest durable response.

The configured preset resolves `$HOME` as root `home` with read, write, and search operations. It defines exact HTTP actions for local model health and model-list routes. Edit its Lua table to change roots, operations, actions, signatures, adapters, or implementations. “Safe” means configured.

Unsafe accepts request-selected PA roots, HTTP coordinates, and absolute process executables. No-host adds no filesystem, HTTP, search, or process capability.

Generated prompts list every resolved root, operation, HTTP action, nested Zinc target, Import, and Lua signature available in that call.
