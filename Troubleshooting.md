# Troubleshooting

## Source process cannot import `kdl`

Rerun the installer for the active Zinc installation. The installer creates `agent/.venv`, installs `agent/requirements.txt`, and rewrites default source-process shebangs.

```bash
python3 bin/install.py
```

## No response appears

Check the turn output packets. The adapter must bind at least one of:

```text
reasoning
response
circuitry
```

A turn ending with only `reasoning` is an error.

## Shell command failed

A failed shell command should still produce a packet with `code`, `output`, and `stderr`. A source-process failure means `shell.py` itself could not run or did not receive valid input.

## Web app does not start

Run the installer again so the bundled web app is built and copied, then use `zn up` for the active config.
