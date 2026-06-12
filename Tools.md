# Governed Shell & Policies

Zinc can run local commands through a governed shell, but system execution is not a manual REPL.

`zn run <shape>` should load the Circuitry system, plan needed parts, execute them, store values, and print outputs.

The governed shell remains the policy boundary for package scripts, adapters, local tools, and explicit environment actions.

## Decisions

- `allow`: run immediately
- `confirm`: ask before running
- `deny`: block

## Built-in modes

### `inspect`

Read-oriented. Allows common inspection commands such as `pwd`, `ls`, `cat`, `rg`, and basic `git` inspection.

### `build`

Development-oriented. Allows common build and test commands such as `zig build`, `zig build test`, `npm test`, and `npm run build`. Risky commands require confirmation.

### `open`

Permissive. Commands are allowed by default and still recorded.

## Adapters

A model adapter receives readable YAML-like data:

```yaml
part: draft
model: careful
params:
  model: gpt-4.1
  temperature: 0.1

instructions: |
  Draft the answer.

takes:
  question:
    type: text
    value: What is Zinc?

gives:
  answer: text
```

It returns typed gives, optional visible text, optional reasoning, and artifacts.
