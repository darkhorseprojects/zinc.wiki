# Shapes

Zinc reads Circuitry files and uses Circuitry to confirm value flow.

Any mapping with `surface` is executable by Zinc:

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

`preserve` is Zinc policy. Circuitry preserves the field as host YAML.
