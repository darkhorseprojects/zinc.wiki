# Fragments and Heads ⟡

Zinc stores exact byte work as **fragments** and moves the current pointer as **heads**.

## Official terms

| Term | Meaning |
| --- | --- |
| **head** | The current pointer for a target/request pair. |
| **fragment** | Exact work for a target/request/result. |
| **target** | The thing Zinc is moving toward. |
| **request** | The exact bytes Zinc sent across the package boundary. |
| **result** | The exact bytes Zinc received back. |

## ◌ Head

```text
head = hash(target + request)
```

A head answers:

> For this target and this request, which fragment is current?

A head is not a lifecycle. It is not a state machine. It is just the pointer.

## ✦ Fragment

```text
fragment = hash(target + request + result)
```

A fragment answers:

> What exact work happened for this target, request, and result?

A fragment stores:

```text
target   why the work was requested
request  exact bytes sent
result   exact bytes returned
time     when Zinc stored it
```

## ⟡ How they move

```text
same target + same request -> same head
changed result             -> same head can point to a new fragment
changed request            -> new head
```

## ▣ Inspect

```bash
zn inspect zinc://fragments
zn inspect zinc://heads
```

## ↯ Read

```bash
zn read zinc://fragments/<fragment>
zn read zinc://heads/<head>
```

Fragment reads return result bytes. Head reads return the pointed fragment id.

## ✧ Why this matters

Zinc does not invent lifecycle states for this.

It either stores another fragment or it errors.

## ✧ Read next

- [Architecture](https://github.com/darkhorseprojects/zinc/wiki/Architecture)
- [Executor](https://github.com/darkhorseprojects/zinc/wiki/Executor)
