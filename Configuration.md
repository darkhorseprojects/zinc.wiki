# Configuration

`package/zinc.md` owns fixed Store/Cygnet paths, model origin, pre-decode byte limits, and the defaults for run, model, and retrieval behavior. The selected preset owns host capabilities and their exact Lua signatures.

Opaque config is strict UTF-8 JSON. Only `version`, `actor`, and `preset` are required:

```json
{"version":1,"actor":"account:42","preset":"safe"}
```

Optional nested overrides merge with package defaults:

```json
{
  "run":{"quota_tokens":12000,"max_model_rounds":12},
  "models":{"chat":{"thinking":false,"maximum_output_tokens":2048}},
  "retrieval":{"chronological":{"records":32,"tokens":8000},"semantic":{"candidates":24,"tokens":4000}}
}
```

`models.chat` also accepts `name`, `maximum_tool_calls`, `maximum_tool_source_bytes`, `maximum_tool_argument_bytes`, and `maximum_response_bytes`. `models.rerank` accepts `name`, `passage_tokens`, and `query_tokens`. `retrieval.semantic` accepts `language`, `depth`, `attention_cutoff`, `terms`, `grounding_tokens`, and `exact_forms`. Unknown fields and invalid types fail. Zero retrieval limits disable their respective stages; run and model ceilings must be positive.

Optional `parent` and `memory` must be supplied together; they select explicit actor-owned coordinates. Without them, Zinc continues from the actor's latest completed durable result. `parent:null,memory:0` begins without history.

PA owns allocation and instruction ceilings; Connector owns concurrency and wall-clock limits. These are not Zinc opaque config fields. Imports come from PA's actual grants rather than from config. Their `document()` members supply model-facing Lua instructions, and generated code accesses them through `require(name)`.

The configured safe preset resolves the OS-provided home directory as root `home` with read, write, and search operations. Unsafe accepts request-selected PA roots, HTTP coordinates, and absolute process executables. No-host adds no filesystem, HTTP, search, or process capability.
