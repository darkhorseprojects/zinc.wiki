# Package Surfaces

Zinc runs package surfaces named by a package ref such as `openai-responses.responses` or `unix-bash.bash`.

Each surface entry owns its runnable boundary: how Zinc starts it and where Zinc selects the values it gives back.

```yaml
surfaces:
  responses:
    about: Produce model text, reasoning text, and requested named outputs.
    python: surfaces/responses.py
    response: response
```

## Package request

For each action, Zinc builds the package request from the selected Circuitry action and sends it on stdin.

```yaml
surface: openai-responses.responses
model: local-llama
text: |
  Answer in one short sentence.
in:
  question: "What is Zinc?"
out:
  answer: "$answer"
```

Host fields such as `model` stay opaque to Zinc. The package decides whether to read them and what they mean.

## Package response

Package response is package-defined bytes. The surface entry tells Zinc where requested local outputs live.

```yaml
surfaces:
  bash:
    about: Run one Bash command through package policy.
    python: surfaces/run.py
    response: response
```

With `response: response`, a requested local output named `output` is selected from `stdout.response.output`.

Preferred stdout shape:

```yaml
response:
  output: |
    ...
  error: |
    ...
  exit: |
    0
```

A surface entry can also use fixed selectors for existing output shapes:

```yaml
surfaces:
  thing:
    command: existing-program
    response:
      answer: result.answer
      score: metrics.score
```

Zinc stores the original response bytes in lineage and maps only the requested local names into the current run state.

## Boundary

Zinc selects and runs package surfaces. Packages own behavior, settings, provider details, command policy, response schemas, examples, scripts, and docs.
