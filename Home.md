# Home

Zinc runs shaped work through packages and records the lineage.

It sits between [Circuitry](https://github.com/darkhorseprojects/circuitry), packages, and [Limbo](https://github.com/darkhorseprojects/limbo-zig):

| Layer | Responsibility |
| --- | --- |
| Circuitry | Confirms shaped YAML and variable flow. |
| Zinc | Resolves package surfaces, builds context, and records lineage. |
| Packages | Provide surface, settings, shapes, scripts, docs, and output meaning. |
| Limbo | Stores rows and bytes. |

## Main pages

| Page | Use it for |
| --- | --- |
| [Architecture](Architecture) | How the layers fit together. |
| [Packages](Packages) | Package identity, sources, requirements, and manifests. |
| [Package Surfaces](Package-Surfaces) | How Zinc runs package surfaces. |
| [Shapes](Shapes) | How Zinc uses Circuitry shape facts. |
| [Executor](Executor) | The run loop that advances work. |
| [URI Reference](URI-Reference) | `zinc://` paths for reading store and package facts. |
| [Update](Update) | Checking for and applying Zinc updates. |

## Boundary

Zinc remembers:

- package name, version, root, source facts, and soft requirements
- selected context sent to package surfaces
- package output bytes
- immutable lineage nodes
- opaque config values

Zinc does not interpret package settings, model responses, shell behavior, provider behavior, or package response schemas.
