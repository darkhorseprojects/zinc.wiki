# Package Software

Zinc runs package software by placing the selected request bytes on the process surface described by the package manifest.

```text
Zinc builds request bytes from the execution context
Zinc passes those bytes to the selected software
Package software writes result bytes
Zinc stores those bytes as lineage output
```

## Package request

```yaml
software: openai-responses.responses
fields:
  model: local-llama
part:
  name: answer
  does: |
    Answer in one short sentence.
  takes:
    question: "What is Zinc?"
  gives:
    answer: "$answer"
```

The package decides which fields it reads and what they mean.

## Package result

A package result is bytes. Zinc stores those bytes without assigning a universal schema.

## Boundary note

Zinc runs package software. It does not own package behavior.
