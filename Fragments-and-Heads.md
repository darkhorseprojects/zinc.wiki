# Fragments and Heads

Zinc stores exact byte work as fragments and points heads at those fragments.

## Terms

| Term | Meaning |
| --- | --- |
| `target` | The thing being advanced, such as a shape path or package shape reference. |
| `request` | Exact request bytes for one advance step. |
| `result` | Exact result bytes returned by package software. |
| `fragment` | Stored target, request, result, and time. |
| `head` | Current fragment pointer for a target/request identity. |

## Identities

```text
head = hash(target + request)
fragment = hash(target + request + result)
```

## Store shape

```text
heads(head, fragment)
fragments(fragment, target, request, result, time)
```

## Boundary note

A head answers where a target/request currently points. A fragment answers what exact bytes were used and returned.
