# Fragments and Heads

Zinc stores exact work bytes as fragments and tracks where each target currently points with heads.

## Terms

| Term | Meaning |
| --- | --- |
| **target** | The shape path and input identity. |
| **request** | The exact bytes sent to package software. |
| **result** | The exact bytes returned by package software. |
| **fragment** | An immutable record of one unit of work: target + request + result + time. |
| **head** | A mutable pointer from a target/request identity to its current fragment. |

## Identities

```text
head     = hash(target + request)
fragment = hash(target + request + result)
```

A head answers: *where does this target/request currently point?*

A fragment answers: *what exact bytes were used and returned for this work?*

## Storage

```text
fragments(fragment, target, request, result, time)
heads(head, fragment)
```

## Inspecting

```bash
zn inspect zinc://fragments
zn inspect zinc://heads
```

## Boundary note

Zinc stores byte-exact records. It does not interpret request or result content — that belongs to the package.
