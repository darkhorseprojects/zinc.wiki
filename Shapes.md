# Shapes

Zinc reads Circuitry files and uses Circuitry to confirm value flow.

Circuitry discovers mappings with `in` or `out`. Zinc executes a discovered mapping when its host fields include `surface`:

```yaml
analysis:
  answer:
    surface: openai-responses.responses
    preserve: true
    in:
      question: $question
      prompt: Answer briefly.
    out:
      answer: $answer
```

`surface` is Zinc navigation. `preserve` is Zinc storage policy. Circuitry preserves both as host YAML.
