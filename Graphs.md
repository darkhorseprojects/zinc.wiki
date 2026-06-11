# Circuitry 0.6 Shapes

Zinc runs Circuitry 0.6 action-shapes. A shape is a small YAML artifact that says what input is needed, what action should happen, and what output should come back.

```yaml
circuitry: "0.6"
name: search-web
about: Search the web, read sources, and return a cited answer.

takes:
  query: text

does: |
  Search for the query.
  Open relevant sources.
  Compare results.
  Return a grounded answer.

gives:
  answer: text
  sources: list
```

## Native fields

Circuitry 0.6 owns only:

- `circuitry`
- `name`
- `about`
- `takes`
- `does`
- `gives`

Everything else is host-specific. Zinc preserves the shape as source, but its runtime is built around those six fields.

## Not Zinc 0.6 concepts

These are not native Zinc/Circuitry 0.6 graph constructs:

- `nodes`
- `edges`
- `ports`
- `graphs`
- `tools`
- `models`
- `agents`
- `sessions`

If an action needs a tool, model, or environment detail, put the requirement in `takes` or `does`, or let the host provide it as context.
