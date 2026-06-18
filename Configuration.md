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
  surface: openai-responses.responses
```

The value is a package ref. Package surfaces and package settings decide what it means.

## Boundary note

Zinc stores configuration values. Packages decide what their settings mean.
