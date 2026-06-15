# Package Software

Zinc runs package software at a simple boundary.

The package receives a request file path and returns result bytes. Zinc does not decide how the package reads settings, calls a model, uses a shell, or formats its answer.

## Run boundary

```text
Zinc writes request bytes to a file
Package software reads that file
Package software writes result bytes
Zinc stores those bytes as a fragment
```

## Package request

A package request contains the information Zinc can provide:

```yaml
shape:
  path: examples/local-llama-answer.circuitry.yaml
  circuitry: "0.7.1"
  name: local llama answer
  takes:
    - $question
  gives:
    - $answer

variables:
  question: "What is Zinc?"

part:
  name: answer
  run: openai-responses.software.responses
  request:
    question: "What is Zinc?"
```

The package decides what fields it needs and how to interpret them.

## Package result

A package result is bytes.

For a model package, those bytes may be YAML with visible text, reasoning, and produced values. For a shell package, those bytes may describe command output and metadata. Zinc stores the bytes without assigning a universal schema.

## Why this boundary exists

Package behavior is where variation lives. Providers change, shells differ, settings differ, and command formats differ.

A file-based request boundary keeps Zinc small and keeps package behavior easy to inspect.

## Design reason

Zinc runs package software. It does not own package software.
