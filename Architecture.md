# Architecture

Zinc is a host runtime.

## Boundaries

- CLI commands parse user intent and load settings.
- Circuitry input is parsed, confirmed, normalized, and materialized into document facts.
- Runtime planning chooses needed parts from stored value and binding facts.
- Package resolution maps `alias.asset` to named paths inside installed packages.
- The store records document facts, runs, parts, values, text payloads, and package installs.

## Determinism

Parallel workers return result drafts. The parent commits drafts in plan order and serializes database writes.
