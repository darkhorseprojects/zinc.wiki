# Package Software

Zinc runs package software through a file-based request boundary.

```text
Zinc writes request bytes to a file
Package software reads that file
Package software writes result bytes
Zinc stores those bytes as a fragment
```

## Package request

```yaml
shape:
  path: examples/local-llama-answer.circuitry.yaml
  circuitry: "0.7.4"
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

The package decides which fields it reads and what they mean.

## Package result

A package result is bytes. Zinc stores those bytes without assigning a universal schema.

## Boundary note

Zinc runs package software. It does not own package behavior.
