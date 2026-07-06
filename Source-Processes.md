# Source Processes

Zinc source processes are Circuitry source processes in the configured agent directory or in returned Circuitry.

They read KDL stdin, write KDL stdout, and exit nonzero when their own contract fails.

Default source processes:

```text
openai-responses.py
shell.py
```

The installer prepares their Python dependencies and rewrites their shebangs to the installed venv Python.

Zinc does not add a command grammar around them. Circuitry names the executable path that should run.

Source processes read their own config. OS permissions decide what they can access. Zinc records their stdout/stderr observations and the AdvanceResult entries Circuitry returns.
