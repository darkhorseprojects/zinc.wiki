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
output "..."
stderr "..."
code 0
shell "sh"
```

## Operation

- **Shell Interpreter**: Unix/macOS uses non-login shell `sh -c`. Windows uses `pwsh` when available, otherwise `powershell.exe`.
- **Command Allowlist**: `shell.py` checks `shell.kdl` in its directory and enforces a flat allowlist of permitted command heads (e.g. `git`, `ls`, `grep`, `zn`). If a command's first token is not permitted, it rejects execution with a descriptive error.
- **Zero Dependencies**: It contains no third-party package dependencies (no `import kdl`) to ensure it executes successfully under any system Python interpreter without virtual environment namespace conflicts.
- **Error Handling**: A command's nonzero exit status is returned as data in the `code` field. `shell.py` itself exits nonzero only when its source-process contract fails, such as missing `cmd` or invalid/non-existent `cwd`.
