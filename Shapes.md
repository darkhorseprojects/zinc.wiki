# Shapes

Zinc reads `.yaml` / `.yml` Circuitry files directly. It also accepts `.md` / `.markdown` files with leading YAML front matter and passes only that front matter to Circuitry.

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
