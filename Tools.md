# Tools

Zinc itself does not provide a general command runner policy layer.

Tools, shells, providers, operating-system behavior, and external integrations belong in packages. A package decides what its adapter or hooks do, and Zinc records the package boundary as fragment work.

Package hooks are manifest paths:

```yaml
setup:
  linux: scripts/setup
check:
  linux: scripts/check
remove:
  linux: scripts/remove
```

Package adapters are also manifest paths:

```yaml
adapter: adapters/responses.py
```

A model profile points at an adapter:

```yaml
models:
  default: local-llama
  local-llama:
    adapter: openai-responses.adapter
    params:
      endpoint: http://127.0.0.1:30000
```

Zinc passes exact request bytes to the adapter and stores exact result bytes in a fragment. The package owns interpretation.
