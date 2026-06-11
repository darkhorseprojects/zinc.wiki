# Governed Shell & Policies

When Zinc runs a shape, it opens a governed shell. Commands typed there are intercepted, checked against policy, executed or denied, and recorded as actions.

## Decisions

- `allow`: run immediately.
- `confirm`: ask before running.
- `deny`: block.

## Built-in modes

### `inspect`

Read-oriented. Allows common inspection commands such as `pwd`, `ls`, `cat`, `rg`, and basic `git` inspection.

### `build`

Development-oriented. Allows common build and test commands such as `zig build`, `zig build test`, `npm test`, and `npm run build`. Risky commands require confirmation.

### `open`

Permissive. Commands are allowed by default and still recorded.

## Approvals

A confirmation can be denied, allowed once, allowed for the current run, or persisted for broader reuse depending on policy scope.

Approvals are stored in Limbo so later runs can explain why an action was permitted.
