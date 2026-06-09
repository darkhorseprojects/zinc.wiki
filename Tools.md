# Governed Shell & Policies

When a shape runs, Zinc starts an interactive governed shell session (REPL). In this shell, environment command execution is intercepted and evaluated against policy definitions to protect the local environment.

## Command Interception

Every typed command runs through an execution policy filter matching pattern rules:
- **`allow`**: The command executes immediately.
- **`confirm`**: Zinc prompts the user for authorization before running the command.
- **`deny`**: The command is blocked from executing.

## Stock Policies

Stock policies are defined for each mode in `src/runtime/action.zig`:

### `inspect` Policy
- **Default**: `deny`
- **Allow list**: `pwd`, `ls`, `cat`, `rg`, `git status`, `git diff`, `git log`
- **Confirm list**: none

### `build` Policy
- **Default**: `confirm`
- **Allow list**: `pwd`, `ls`, `cat`, `rg`, `git status`, `git diff`, `git log`, `zig build`, `zig build test`, `npm test`, `npm run build`
- **Confirm list**: `npm install`, `rm`, `chmod`

### `open` Policy
- **Default**: `confirm`
- **Allow list**: `*` (any command)
- **Confirm list**: none

## Approvals Flow

If a command requires confirmation or is not explicitly allowed, Zinc prompts for user input:
- **`allow once`**: Run the command this one time.
- **`allow next N times`**: Pre-approve the command for N subsequent runs.
- **`allow for this run`**: Pre-approve for the lifetime of this shape execution.
- **`allow for this workspace`**: Pre-approve globally within the local workspace.
- **`deny`**: Do not run.

Approvals are hashed and persisted in the approvals database table so decisions can be reused across runs.
