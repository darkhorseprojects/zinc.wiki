# Tools

Zinc can run local commands through governed runtime policy.

Policy controls mode and scope. Command output is stored with the run when it is large enough to need an artifact reference.

```yaml
mode: build
scope: project
```

Runtime command artifacts can be read through `zinc://` refs when a command produces truncated output.
