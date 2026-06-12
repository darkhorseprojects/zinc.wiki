# Traces & URIs

Zinc records each run as an inspectable trace.

The `zinc://` URI scheme reads runtime state and package assets.

## Runs and plans

```text
zinc://run/<run_id>
zinc://run/<run_id>/plan
zinc://run/<run_id>/part/<part_name>
```

## Values

```text
zinc://run/<run_id>/value/<value_name>
zinc://value/<value_id>
```

Values are typed. Unknown type labels are preserved and can still have previews and artifacts.

## Reasoning and artifacts

```text
zinc://run/<run_id>/reasoning/<part_name>
zinc://run/<run_id>/artifact/<artifact_name>
zinc://artifact/<artifact_id>
```

Reasoning is stored when an adapter returns a reasoning summary or provider reasoning field.

## Documents and packages

```text
zinc://doc/<doc_id>
zinc://package/<name>
zinc://package/<name>@<version>
zinc://package/<name>/shape/<shape>
zinc://package/<name>/asset/<kind>/<asset>
```

## Commands

```bash
zn read <uri-or-file>
zn inspect <uri-or-file>
```

`read` prints the content or value. `inspect` explains the object: run status, plan, part state, value type, package asset target, or artifact metadata.
