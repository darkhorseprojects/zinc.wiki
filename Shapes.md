# Shapes

Zinc reads Circuitry shape files and uses Circuitry to confirm value flow.

## What Zinc reads

Circuitry gives Zinc enough facts to run each step:

- visible inputs declared by the shape
- steps inside `steps`
- local input names for each step
- text in `text`
- local output names and visible variables in `out`
- generic host fields such as `surface` or `model`

## Stored bytes

For each package surface call, Zinc stores:

- the selected request sent to the package surface
- the package response bytes
- the lineage node that connects them

## Boundary

Circuitry confirms shaped YAML. Zinc uses those facts to build package requests and record lineage. Packages decide what the request means.
