# Examples

## Run a math shape

```bash
zn run examples/compute-math.circuitry.yaml a=2 b=3
```

## Inspect stored fragments

```bash
zn inspect zinc://fragments
```

## Move a head

Running a shape with the same target and request updates the matching head to the fragment that contains the result.

```bash
zn run examples/local-llama-answer.circuitry.yaml question="What is Zinc?"
```

## Read a package manifest node

```bash
zn read zinc://packages/openai-responses/manifest/software/responses
```

## Read a package file

```bash
zn read zinc://packages/openai-responses/files/software/responses.py
```

## Why examples are small

Examples show the smallest useful behavior. Zinc is intentionally small, so examples stay close to the core: run, inspect, read, and manage packages.
