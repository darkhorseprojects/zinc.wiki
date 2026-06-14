# Package Software ▣

Shell, provider, model, and OS behavior live in packages.

```text
openai-responses.software.responses
unix-bash.software.run
powershell.software.run
```

Zinc only resolves the manifest path, runs the program with a request file path, and stores the resulting bytes.

## ◌ Bash package

`unix-bash` owns Bash command execution.

```yaml
uses.shell:
  run: unix-bash.software.run
  command: pwd
  gives:
    output: $out
```

The package reads request bytes, checks its own package settings, and runs:

```bash
bash -lc '<command>'
```

## ✦ PowerShell package

`powershell` owns PowerShell command execution.

```yaml
uses.shell:
  run: powershell.software.run
  command: Get-Location
  gives:
    output: $out
```

The package reads request bytes, checks its own package settings, and runs PowerShell with the selected command.

## ▣ Ownership

Package-owned concepts include:

```text
commands
shell selection
cwd
environment
timeouts
stdout
stderr
mode
scope
policy allow/deny/ask
provider params
model settings
docs
```

Zinc-owned concepts remain:

```text
packages
manifest paths
fragments
heads
config refs
```

## ✧ Read next

- [Packages](https://github.com/darkhorseprojects/zinc/wiki/Packages)
- [Configuration](https://github.com/darkhorseprojects/zinc/wiki/Configuration)
