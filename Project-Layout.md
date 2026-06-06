# Project layout

A project may have a local `.zinc/` directory. It is Zinc's project workspace.

```text
.zinc/
  graphs/                          project graphs
  generated/                       Zinc-written wiring
  packages/                        installed package code and assets
  config/                          project and package config
  runtime/                         package working runtime
  sessions/                        conversation transcripts
  logs/                            runtime logs
  tmp/                             short-lived temporary files
```

## The four package-facing directories

```text
.zinc/packages/<name>/             installed package code/assets
.zinc/config/packages/<name>.yaml  user/project package config
.zinc/runtime/packages/<name>/     package-created working files
.zinc/generated/                   Zinc-created package wiring
```

This is the important split:

| Directory | Meaning | User-authored? | Replaceable? |
| --- | --- | --- | --- |
| `.zinc/packages/<name>` | installed package source, prompts, tools, scripts, assets | no | yes |
| `.zinc/config/packages/<name>.yaml` | project choices for a package | yes | no |
| `.zinc/runtime/packages/<name>` | venvs, builds, local runtime files | no | yes, with setup cost |
| `.zinc/generated` | files Zinc writes from installed package metadata | no | yes |

The package directory is not a junk drawer. Official packages keep venvs, compiled helpers, and large working files out of `.zinc/packages/<name>`.

## `graphs/`

Project graphs live here:

```text
.zinc/graphs/zinc-loop.circuitry.yaml
```

Local package installs may patch this graph so the selected model has package prompts and tools. It remains a project graph and should be reviewable.

## `generated/`

Generated package resources live here:

```text
.zinc/generated/packages.circuitry.yaml
```

This file is derived from installed package manifests. It is imported by the local loop graph when packages add prompt or file inputs.

Do not hand-author generated files. Regenerate them by installing, removing, or updating packages.

## `config/`

Project package config lives here:

```text
.zinc/config/packages/browser.yaml
.zinc/config/packages/computer.yaml
```

Example browser config:

```yaml
cdp_url: "http://127.0.0.1:9222"
```

Example alternate browser config:

```yaml
devtools_active_port: "~/.config/chromium/DevToolsActivePort"
```

Config is user intent. It should survive package replacement.

## `runtime/`

Runtime is a package working area:

```text
.zinc/runtime/packages/browser/.venv
.zinc/runtime/packages/computer/locateanything/.venv
.zinc/runtime/packages/computer/build/wayland-borrow-input
```

Runtime files are allowed to be large or expensive. They are not package source and not user-authored config.

## `sessions/`

Sessions are JSONL transcripts used for continuity, replay, compaction, and recovery:

```text
.zinc/sessions/<id>.jsonl
.zinc/sessions/last
```

They are internal storage, not a hand-authored format.

## `tmp/`

Temporary staging goes here:

```text
.zinc/tmp/
```

Examples: package clone staging and shell scratch files. These should be disposable.

## Global platform layout

Zinc also has platform config/data locations for installed stock files and global packages:

```text
Linux config:   $XDG_CONFIG_HOME/zinc/config.yaml or ~/.config/zinc/config.yaml
Linux data:     $XDG_DATA_HOME/zinc or ~/.local/share/zinc
macOS config:   ~/Library/Application Support/zinc/config.yaml
macOS data:     ~/Library/Application Support/zinc
Windows config: %APPDATA%\zinc\config.yaml
Windows data:   %APPDATA%\zinc
```

Project `.zinc/` is separate from platform data. Project package config and runtime should stay local to the project unless there is a deliberate reason to install globally.
