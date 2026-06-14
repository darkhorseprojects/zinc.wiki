# Examples ✧

## ▣ Inspect package facts

```bash
zn inspect zinc://packages
zn inspect zinc://packages/openai-responses
```

Output shape:

```text
package openai-responses
  version: 0.3.0
  root: ...
  source: ...@openai-responses-v0.3.0
```

## ▣ Inspect fragments and heads

```bash
zn inspect zinc://fragments
zn inspect zinc://heads
```

## ↯ Read a package file

```bash
zn read zinc://packages/unix-bash/files/software/run.py
```

## ⟡ Read a manifest node

```bash
zn read zinc://packages/unix-bash/manifest/software/run
```

Output:

```text
software/run.py
```

## ↯ Run a shape

```bash
zn run examples/local-llama-answer.circuitry.yaml question="what is zinc?"
```

Zinc stores exact request and result bytes as fragments and moves heads as the run advances.
