# Package Software

Zinc runs package software named by a package ref such as `openai-responses.responses` or `unix-bash.bash`.

Each software entry owns its runnable boundary: how Zinc starts it and where Zinc selects the values it gives back.

```yaml
software:
  responses:
    about: Produce model text, reasoning text, and requested named outputs.
    python: software/responses.py
    gives: gives
```

## Package request

For each action, Zinc builds the package request from the selected Circuitry action and sends it on stdin.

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

Package output is package-defined bytes. The software entry tells Zinc where requested local outputs live.

```yaml
software:
  bash:
    about: Run one Bash command through package policy.
    python: software/run.py
    gives: gives
```

With `gives: gives`, a requested local output named `output` is selected from `stdout.gives.output`.

Preferred stdout shape:

```yaml
gives:
  output: |
    ...
  error: |
    ...
  exit: |
    0
```

A software entry can also use fixed selectors for existing output shapes:

```yaml
software:
  thing:
    command: existing-program
    gives:
      answer: result.answer
      score: metrics.score
```

Zinc stores the original output bytes in lineage and maps only the requested local names into the current run state.

## Boundary

Zinc selects and runs package software. Packages own behavior, settings, provider details, command policy, output schemas, examples, scripts, and docs.
