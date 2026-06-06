# Zinc wiki

Zinc is a small runtime for Circuitry graphs over OpenAI-compatible chat completion endpoints.

Circuitry describes the graph. Zinc supplies the runtime boundary: model calls, tools, sessions, packages, project layout, and local permissions.

## Pages

- [Architecture](Architecture.md): what Zinc owns, what Circuitry owns, and how a run moves through the runtime.
- [Project Layout](Project-Layout.md): every `.zinc/` directory and what belongs there.
- [Configuration](Configuration.md): model endpoints, project config, and package config.
- [Graphs](Graphs.md): Circuitry graph shape as Zinc runs it.
- [Runtime](Runtime.md): resources, URI materialization, model calls, compaction, and execution flow.
- [Tools](Tools.md): builtins, package tools, handlers, and safety boundaries.
- [Packages](Packages.md): manifests, install patches, generated wiring, and package author rules.
- [Browser Package](Browser-Package.md): choosing a Chromium-family browser and configuring CDP.
- [Sessions](Sessions.md): JSONL transcripts, replay, compaction, and recovery.

## Core vocabulary

| Term | Meaning |
| --- | --- |
| graph | YAML source declaring resources and exports |
| resource | graph node materialized or executed by Zinc |
| model | graph resource that calls a configured endpoint |
| tool | named runtime capability available only when declared by a model |
| package | installed capability: prompts, tools, graphs, files, and scripts |
| prompt | text resource loaded through `prompt:<id>` |
| runtime | package working area: venvs, builds, downloaded working files |
| generated | Zinc-written wiring derived from installed packages |
| session | JSONL transcript used for replay, compaction, and continuity |

## Design rules

- Graphs are explicit. A model only sees listed inputs and may only call listed tools.
- Zinc is endpoint-only. It does not download models, build inference engines, or run a default server.
- Packages are explicit. Installing a package can patch a local loop graph, but prompts and tools still appear in the graph.
- Installed package directories are code and assets. Runtime files do not belong inside them.
- Generated files are generated. User-authored graphs stay under `.zinc/graphs`; Zinc-written package wiring lives under `.zinc/generated`.
- Tool success is not task success. A model should verify meaningful changes by observing or inspecting after actions.
