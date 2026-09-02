# Configuration

`zinc.md` owns behavior and model facts. `host.md` owns authority.

Static model facts are endpoint, model identity, template/tokenizer endpoints, context size, and reranker passage capacity. Static memory facts are Store/Cygnet paths and semantic language/depth/attention behavior.

`host.md` grants the package root, exact model origin, `rg` argv shape, explicit shell shape, cwd, and per-process child-to-Agent environment mappings. It defines no `ZINC_*` or `PA_*` variables and no operational defaults. Generated process calls use concrete canonical programs/argv and provide timeout and stdin/stdout/stderr limits.

`argv[1]` is the actor. Optional strict JSON in `argv[2]` may contain:

- `maximum_model_calls`
- `maximum_output_tokens`
- `maximum_tool_calls`
- `maximum_event_bytes`
- `maximum_record_bytes`
- optional HTTP timeout/request/response fields
- optional chronological, semantic, grounding, form, and candidate retrieval fields

Unknown or invalid fields fail. Missing fields are unbounded at Zinc’s layer. A supplied model-call counter is shared by root and nested requests.

Zinc ships `agent-connector.yaml` with a recommended policy and explicit runtime mapping but no Discord IDs. Connector serializes that YAML mapping only at the argv JSON boundary.
