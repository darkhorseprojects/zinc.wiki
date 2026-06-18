# Home

Zinc runs shaped work through packages and records the lineage.

It sits between [Circuitry](https://github.com/darkhorseprojects/circuitry), packages, and [Limbo](https://github.com/darkhorseprojects/limbo-zig):

| Layer | Responsibility |
| --- | --- |
| Circuitry | Confirms shaped YAML and variable flow. |
| Zinc | Resolves package software, builds context, records lineage, and moves heads. |
| Packages | Provide software, settings, shapes, scripts, docs, and output meaning. |
| Limbo | Stores rows and bytes. |

## Main pages

| Page | Use it for |
| --- | --- |
| [Architecture](Architecture) | How the layers fit together. |
| [Fragments and Heads](Fragments-and-Heads) | How Zinc records lineage. |
| [Packages](Packages) | Package identity, sources, links, and manifests. |
| [Package Software](Package-Software) | How Zinc runs package software. |
| [Shapes](Shapes) | How Zinc uses Circuitry shape facts. |
| [Executor](Executor) | The run loop that advances work. |
| [URI Reference](URI-Reference) | `zinc://` paths for reading store and package facts. |
| [Update](Update) | Checking for and applying Zinc updates. |

## Boundary

Zinc remembers:

- package name, version, root, source facts, and soft links
- selected context sent to package software
- package output bytes
- immutable lineage nodes
- movable heads
- opaque config values

Zinc does not interpret package settings, model responses, shell behavior, provider behavior, or package output schemas.
