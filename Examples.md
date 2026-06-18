# Examples

## Run a math shape

```bash
zn run examples/compute-math.circuitry.yaml a=2 b=3
```

## Run a local model shape

```bash
zn run examples/local-llama-answer.circuitry.yaml question="What is Zinc?"
```

## Inspect lineage

```bash
zn inspect zinc://fragments
zn inspect zinc://heads
```

## Read a package manifest node

```bash
zn read zinc://packages/openai-responses/manifest/software/responses
```

## Read a package file

```bash
zn read zinc://packages/openai-responses/files/software/responses.py
```

## Manage packages

```bash
zn pkg list
zn pkg links
zn pkg update all --dry-run
```

## Why examples are small

Examples stay close to Zinc's core: run shaped work, inspect lineage, read package material, and manage packages.
