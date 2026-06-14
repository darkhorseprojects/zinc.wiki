# Runtime

Zinc runtime state is an open Limbo fragment fabric.

```text
~/.zinc/zinc.db
```

The core tables are:

```text
packages(package, root)
fragments(fragment, target, request, result, time)
choices(choice, fragment)
config(key, value)
```

## Run flow

1. Load config.
2. Resolve package refs from registered package roots and package manifests.
3. Load and confirm the Circuitry file through `circuitry-zig`.
4. Prepare an assembly fragment for the source path and run args.
5. Advance the assembly.
6. For each ready package boundary, build the exact package input bytes.
7. Compute `choice = hash(target + request)`.
8. Use the chosen fragment if one exists.
9. Otherwise call the package, store `fragment = hash(target + request + result)`, and write the choice.
10. Complete the assembly with the final result material.

## Reuse and adjustment

Repeated equivalent work selects the existing fragment:

```text
same target + same request -> same choice -> chosen fragment -> no package call
```

Changing input, instruction material, model adapter, params, or package target changes the request or target and therefore changes the choice.

Fragments are durable completed work. Choices are current memory.

## Values

Values are not a table. Values exist in assembly material and package request/result material.

Zinc does not classify payload media or schema in the database. Packages interpret their own request/result bytes.

## Composition

A `shape:` part maps parent values into the child shape, runs child package boundaries, maps child output values back to the parent, and records the child shape work as fragment material too.

Nested structure is material inside assembly/shape fragments, not a separate placement table.
