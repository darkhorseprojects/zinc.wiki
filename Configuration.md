# Configuration

Zinc reads opaque configuration values.

## Locations

```text
.zinc/config.yaml
~/.zinc/config.yaml
```

## Example

```yaml
defaults:
  run: openai-responses.software.responses
```

The value is a package reference. Package software and package settings decide what it means.

## Boundary note

Zinc stores configuration values. Packages decide what their settings mean.
