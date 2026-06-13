# Shapes

Zinc runs shape files and nested shape parts.

A shape part can point to a local file:

```yaml
uses:
  answer:
    shape: ./parts/short-answer.circuitry.yaml
```

A shape part can point to a package asset:

```yaml
zinc:
  packages:
    responses: openai-responses@0.1.8

uses:
  answer:
    shape: responses.shapes.short_answer
```

Package shape assets are named paths in the package manifest.

Nested shape runs receive only the values named in the parent part's local `takes`, and return only the values wired by the parent part's local `gives`.
