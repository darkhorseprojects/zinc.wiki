# Configuration

`package/zinc.md` owns fixed Store/Cygnet paths, the trusted model origin and API paths, pre-decode byte limits, and the defaults for run, model, and retrieval behavior. The selected preset owns host capabilities and their exact Lua signatures.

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

`run` additionally accepts `maximum_tool_result_bytes` (at least 128; default 8,192). `models.chat` accepts `name`, `thinking` (default true), and the output/tool/response ceilings. `models.rerank` accepts `name`, `passage_tokens`, and `query_tokens`. To change model network destinations, edit the trusted `model.origin`, `model.chat.endpoint`/`tokenize`, and `model.rerank.endpoint`/`tokenize` fields in `package/zinc.md`. They default to llama-server's routes and are intentionally not opaque overrides: a caller cannot redirect private prompts or history. The safe preset's HTTP actions are separate capability grants and do not follow model-origin edits. `retrieval.semantic` accepts `language`, `depth`, `attention_cutoff`, `terms`, `grounding_tokens`, `exact_forms`, `candidates`, and `tokens`. Unknown fields and invalid types fail. Zero record/token/term/candidate limits can disable their respective retrieval work; run and model numeric ceilings must be positive. Numeric defaults are trusted maximum per-call values, except a higher semantic attention cutoff may narrow retrieval. The bounded default retrieval is 256 chronological records/30,000 tokens and 64 semantic candidates/30,000 tokens. Before every completion, Zinc counts the complete server-rendered chat template and reserves output plus 4,096 tokens of headroom within the effective chat slot.

Optional `parent` and `memory` must be supplied together; they select explicit actor-owned coordinates. Without them, Zinc continues from the actor's latest completed durable result. `parent:null,memory:0` begins without history.

PA owns allocation and instruction ceilings; Connector owns concurrency and wall-clock limits. These are not Zinc opaque config fields. Connector's policy `overrides` explicitly grants which top-level opaque fields a caller can alter; absent grants deny changes. The tracked policy seals authenticated `actor` and the selected `preset` while permitting approved runtime tuning and actor-owned coordinates. Imports come from PA's actual grants rather than from config. Their `document()` members supply model-facing Lua instructions, and generated code accesses them through `require(name)`.

The configured safe preset resolves the OS-provided home directory as root `home` with read, write, and search operations. Read and write use PA's root handle. Search runs ripgrep from the selected configured root, filters to the requested relative directory, and does not traverse symlinks discovered beneath that root. Its process pathname does not protect against another process replacing the configured root while a search starts. Use `.` to search the entire named root; file paths may start with `./`. Unsafe accepts request-selected PA roots, HTTP coordinates, and absolute process executables; a root of `.` selects the package directory. No-host adds no filesystem, HTTP, search, or process capability.
