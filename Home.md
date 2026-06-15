# Home

Zinc stores package facts, exact work bytes, and current pointers.

It sits over Limbo and works with Circuitry and packages:

| Layer | Responsibility |
| --- | --- |
| Circuitry | Confirms shaped YAML and variable flow. |
| Zinc | Stores package facts, fragments, heads, and config. |
| Packages | Provide software, settings, shapes, scripts, and docs. |
| Limbo | Stores rows and bytes. |

## Main pages

| Page | Purpose |
| --- | --- |
| [Architecture](Architecture.md) | Boundary between Zinc, Circuitry, packages, and Limbo. |
| [Fragments and Heads](Fragments-and-Heads.md) | Exact byte records and current pointers. |
| [Packages](Packages.md) | Package identity, roots, and manifest navigation. |
| [Package Software](Package-Software.md) | Package request and result boundary. |
| [Shapes](Shapes.md) | Raw shape bytes and confirmed shape facts. |
| [Executor](Executor.md) | How `zn run` advances work. |
| [URI Reference](URI-Reference.md) | `zinc://` read paths. |
| [Update](Update.md) | Zinc self-update. |

## Boundary

Zinc remembers:

- package name, version, root, and source facts
- raw shape bytes
- package request bytes
- package result bytes
- fragment and head identities
- opaque config values

Zinc does not interpret package settings, model responses, shell behavior, provider behavior, or output schemas.
