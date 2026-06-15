# URI Reference

Zinc reads store and package facts with `zinc://` paths.

## Store paths

| Path | Returns |
| --- | --- |
| `zinc://packages` | Installed package facts. |
| `zinc://fragments` | Stored fragment records. |
| `zinc://heads` | Current head pointers. |
| `zinc://config` | Opaque config values. |

## Package manifest paths

```text
zinc://packages/<package>/manifest/<path>
```

Example:

```text
zinc://packages/openai-responses/manifest/software/responses
```

## Package file paths

```text
zinc://packages/<package>/files/<relative/path>
```

Example:

```text
zinc://packages/openai-responses/files/software/responses.py
```
