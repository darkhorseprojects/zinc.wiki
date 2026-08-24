# Host

[`host.md`](https://github.com/darkhorseprojects/zinc/blob/main/host.md) is the user-authored host registration. It contains the capability guide, file roots, HTTP origins, inherited process variables, executable/argv commands, and a short Program cell:

```lua
require("src.dependencies").activate(package.directory)
return require("src.host").new(document.Host)
```

`src.dependencies` and `src.host` are explicitly authorized. `host.md` remains restricted. It activates Zinc's package-local Lua closure before opening Host, then returns the narrower concrete capability registered as `host`.

## Files

```lua
local files = require("host").files
files.read { path = "src/run.lua" }
files.edit { path = "src/run.lua", edits = {{ oldText = "old", newText = "new" }} }
files.write { path = "src/new.lua", content = "return {}\n" }
```

Reads return the complete UTF-8 file unless the caller supplies line `offset` or `limit`. Edits require unique non-overlapping exact matches, recheck before atomic publication, and preserve the existing Unix permission bits. New files retain the host's private temporary-file mode. Roots prevent escape.

## HTTP

`require("host").http` contacts only configured origins. Redirects are disabled and connection-managed headers are rejected. There is no secondary request or response byte cap.

## Processes

`require("host").run` starts only configured programs. Each command supplies an argv JSON array. Exact `{{name}}` arguments receive one string; `{{name...}}` expands an array. No shell quoting, raw source, or script renderer exists. Only explicitly listed environment variables are inherited.
