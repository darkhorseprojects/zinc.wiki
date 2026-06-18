# Package Software

Zinc runs package software named by a package ref such as `openai-responses.responses` or `unix-bash.bash`.

The package manifest says what part of Zinc's execution context the software wants and how Zinc should name the values it gives back.

```yaml
interface:
  request: context
  output:
    answer: gives.answer

software:
  responses:
    python: software/responses.py
```

## Selected context

For each action, Zinc builds a small package-facing context and sends it on stdin.

```yaml
software: openai-responses.responses
model: local-llama
does: |
  Answer in one short sentence.
takes:
  question: "What is Zinc?"
gives:
  answer: "$answer"
```

Host fields such as `model` stay opaque to Zinc. The package decides whether to read them and what they mean.

## Package output

Package output is package-defined bytes. The manifest maps selectors from that output to local names Zinc can use in the Circuitry flow.

```yaml
interface:
  output:
    output: output
    error: error
    exit: exit
```

Zinc stores the original output bytes in lineage and maps only the requested local names into the current run state.

## Boundary

Zinc selects and runs package software. Packages own behavior, settings, provider details, command policy, and output schemas.
