# Examples

## Run a math shape

```bash
zn run examples/compute-math.circuitry.yaml a=2 b=3
```

## Run a local model shape

```bash
zn run examples/local-llama-answer.circuitry.yaml question="What is Zinc?"
```

## Read a package manifest node

```bash
zn read zinc://packages/openai-responses/manifest/surfaces/responses
```

## Read a package file

```bash
zn read zinc://packages/openai-responses/files/surfaces/responses.py
```

## Manage packages

```bash
zn pkg list
zn pkg requirements
zn pkg update all --dry-run
```

## Why examples are small

Examples stay close to Zinc's core: run shaped work, read package material, and manage packages.
