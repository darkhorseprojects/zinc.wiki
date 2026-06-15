# Executor

Zinc advances work by running package software.

## Flow

```text
prepare(source, args) -> assembly_fragment
advance(assembly_fragment) -> assembly_fragment
```

If an advance step cannot move, it returns an error.

## Run loop

`zn run` loops until the assembly fragment contains final result bytes.

```text
read shape
confirm shape
prepare request
run package software
store result
move head
repeat while more parts remain
```

## Boundary note

Advance either moves the fragment or returns an error. Completion is detected from result bytes.
