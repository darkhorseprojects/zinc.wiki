# Configuration

Zinc config is KDL.

```kdl
store "/path/to/zinc.db"
turn "/path/to/agent/turn.md"
zinc-dir "/path/to/zinc-home"
agent-dir "/path/to/zinc-home/agent"
python "/path/to/zinc-home/agent/.venv/bin/python"
raw-context-bytes 8192
packet-overflow-bytes 65536
```

`agent-dir` is editable user state. It contains the configured turn and source processes.

`python` is the interpreter used by the default Python source processes. The installer creates it under `agent/.venv`.

`raw-context-bytes`: byte budget for the raw tail section and head packet refs in assembled context.

`packet-overflow-bytes`: maximum packet size stored inline in the store. Larger packets are written to an OS temp file; the packet row stores a tail and a pointer.

`zn up`, `zn down`, `zn logs`, and `zn status` manage the bundled Zinc web app using `web.pid` and `web.log` in the Zinc home.

Default homes:

```text
Linux:   ${XDG_CONFIG_HOME:-~/.config}/zinc
macOS:   ~/Library/Application Support/Zinc
Windows: %APPDATA%\Zinc
```

`zn here` creates project-local store/config in `./.zinc`.
