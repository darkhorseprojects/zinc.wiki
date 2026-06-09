# Circuitry 0.6 Shapes

In Circuitry 0.6, "graphs" are simplified into portable action-shapes. They represent the smallest useful action pattern for turning inputs into outputs.

Circuitry 0.6 files use the `.circuitry.yaml` extension.

## Native Fields

Only six fields are native to Circuitry 0.6:

- **`circuitry`**: Set to `"0.6"`.
- **`name`**: A short name identifying the shape.
- **`about`**: An optional human-readable description of what the shape does.
- **`takes`**: Declares inputs (e.g. text, files, parameters).
- **`does`**: The action steps, written as a list or block of text.
- **`gives`**: Declares the outputs produced by the shape.

## Non-Native / Deprecated Fields

Concepts from Circuitry 0.5 are deprecated and not natively supported:
- `nodes`
- `edges`
- `ports`
- `graphs`
- `tools`
- `models`
- `agents`
- `sessions`

If present, the parser flags them as warnings, suggesting they be folded into `takes`, `does`, or `gives`.

## Example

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
