# Tools

Tools are named runtime capabilities. A Zinc model can only call tools declared by its active `model` resource.

## Builtin tools

Stock Zinc exposes these builtin tool names:

- `read`
- `write`
- `edit`
- `bash`
- `run_graph`

A graph still has to declare them:

```yaml
resources:
  assistant:
    model:
      tools:
        - read
        - bash
        - run_graph
```

## Package tools

Packages can add tools through external handlers:

- `process`
- `http`
- `mcp`

Process example:

```yaml
tools:
  hello_process:
    description: Run the packaged hello process tool.
    input:
      name: string
    handler:
      process:
        command:
          linux: tools/hello-process
          macos: tools/hello-process
          windows: tools/hello-process.cmd
```

The package manifest declares the tool. The graph model resource decides whether the tool is available.

## Scripts are not tools

Package scripts run through the CLI:

```bash
zn pkg exec browser setup
zn pkg exec browser check
```

Scripts are for setup, checks, and maintenance. They are not callable by the model unless the package also exposes an explicit tool.

## `bash`

`bash` is the general local shell tool. Zinc applies runtime policy before it runs a command.

Use shell for inspection and diagnostics. Avoid using shell as a hidden implementation of a higher-level package capability when a clear package tool would be better.

## `run_graph`

`run_graph` asks Zinc to run another graph at runtime. Use it when a model needs to choose or invoke a graph dynamically.

For known graph composition, prefer a declarative `run` resource in the graph.

## Tool success

Tool success is narrow.

Examples:

- A browser input tool can report that input was sent.
- A computer input tool can report that pointer or keyboard events were sent.
- A shell command can report exit code `0`.

None of those automatically prove the user's task succeeded. If the task depends on visible UI, browser state, files, or external service state, inspect again after the action.

## Safety boundary

Only run graphs and packages you trust. When a graph declares tools, Zinc can perform local effects through those tools.

Package authors should make tool contracts honest. Do not report broad success when only a low-level event was sent.
