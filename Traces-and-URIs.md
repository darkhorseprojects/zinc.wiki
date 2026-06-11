# Traces & URIs

Zinc records each run as a trace.

The `zinc://` URI scheme gives a read surface over stored runtime state and package assets.

## Run state

```text
zinc://run/<run_id>
zinc://run/<run_id>/action/<seq>
zinc://run/<run_id>/stdout
zinc://run/<run_id>/stderr
zinc://run/<run_id>/artifact/<name>
```

## Documents

```text
zinc://doc/<doc_id>
```

## Packages

```text
zinc://package/<name>
zinc://package/<name>/shape/<shape>
```

## Policy

```text
zinc://approval/<approval_id>
```
