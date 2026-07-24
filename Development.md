# Development

Use sibling checkouts:

```text
workspace/
├── circuitry/
└── zinc/
```

```sh
cd zinc
deno task check
deno task bench
```

Tests cover Slice overflow, recall, child Database ownership, Environment policy, Builder lifecycle, Agent introspection, and a Responses mock. Benchmarks measure 1,000 Slice appends and Porter recall.

For a local full run, copy `user.example.md` to `user.md`, start the configured llama.cpp server, and invoke `examples/run.md` through the sibling Circuitry CLI.

CI checks Linux, macOS, and Windows using Deno 2.9.3 and the Circuitry repository. Releases run only from semantic-version tags, verify `VERSION`, rerun checks, and create a GitHub release.
