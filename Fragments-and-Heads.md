# Fragments and Heads

Zinc stores exact byte work as fragments and moves heads to those fragments.

## Terms

| Term | Meaning |
| --- | --- |
| `target` | The thing being advanced, such as a shape path or package shape reference. |
| `request` | The exact request bytes used for one advance step. |
| `result` | The exact result bytes returned by package software. |
| `fragment` | A stored record of target, request, result, and time. |
| `head` | The current fragment pointer for a target and request identity. |

## Identities

A head is the identity of the target and request:

```text
head = hash(target + request)
```

A fragment is the identity of the target, request, and result:

```text
fragment = hash(target + request + result)
```

This makes repeated work predictable. If the same target, request, and result are produced again, Zinc stores or reuses the same fragment identity.

## Why heads exist

A head answers a practical question: where is this target/request currently pointing?

That is enough for Zinc. It does not need a separate table for package-specific progress vocabulary.

## Why fragments exist

A fragment answers a different question: what exact bytes were used and returned for this piece of work?

The answer is stored directly. Zinc does not need to interpret those bytes as JSON, universal values, package settings, model responses, shell output, or any other package-specific format.

## Design reason

The split is simple:

- `head` points to the current fragment.
- `fragment` stores exact bytes.
- Zinc does not add hidden meaning to either one.
