# Shell Source Process

`shell.py` is a source process. It only runs when a Circuitry document names it.

Input:

```kdl
cmd "git status --short"
cwd "/repo"
```

Output:

```kdl
cmd "git status --short"
output ""
stderr ""
code 0
shell "sh"
```

Unix/macOS uses `sh -lc`. Windows uses `pwsh` when available, otherwise `powershell.exe`.

A command's nonzero exit status is data in `code`. `shell.py` itself exits nonzero only when its source-process contract fails, such as missing `cmd` or invalid `cwd`.
