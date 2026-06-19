# Architecture

Circuitry flattens grouped value boundaries.

Packages expose surfaces and return YAML fields.

Zinc:

- finds mappings with `surface`
- advances mappings whose inputs are available
- keeps current values in memory
- uses OS temp as cache
- writes events and packets to Limbo
