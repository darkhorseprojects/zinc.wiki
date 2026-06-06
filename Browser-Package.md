# Browser package

The official browser package controls Chromium-family browsers through Browser Harness and CDP.

Use it for web pages before falling back to desktop computer-use. Browser CDP can inspect DOM state, URL, title, scroll position, inputs, and network-visible page state more directly than screenshots.

## Choosing the browser

Choose a browser by configuring the CDP endpoint or the browser's `DevToolsActivePort` file.

Create:

```text
.zinc/config/packages/browser.yaml
```

Use one of these keys.

### `cdp_url`

Use this when you start a browser with a known remote debugging port:

```yaml
cdp_url: "http://127.0.0.1:9222"
```

Example launch shape:

```bash
chromium --remote-debugging-port=9222 --user-data-dir=/tmp/zinc-chromium-profile
```

### `cdp_ws`

Use this when you already know the browser WebSocket URL:

```yaml
cdp_ws: "ws://127.0.0.1:9222/devtools/browser/..."
```

### `devtools_active_port`

Use this when a Chromium-family browser writes a `DevToolsActivePort` file:

```yaml
devtools_active_port: "~/.config/chromium/DevToolsActivePort"
```

Helium example:

```yaml
devtools_active_port: "~/.config/net.imput.helium/DevToolsActivePort"
```

Chrome example:

```yaml
devtools_active_port: "~/.config/google-chrome/DevToolsActivePort"
```

Brave example:

```yaml
devtools_active_port: "~/.config/BraveSoftware/Brave-Browser/DevToolsActivePort"
```

## Auto-detection

If no config file exists, the package checks common Chromium-family `DevToolsActivePort` files, including Helium, Chrome, Chromium, Brave, and Edge.

Auto-detection is convenience, not identity. If multiple browsers are running, configure the one you want.

## Setup and check

```bash
zn pkg exec browser setup
zn pkg exec browser check
```

`browser check` prints the package runtime path, the config path, detected `DevToolsActivePort` candidates, and Chromium executable candidates.

## Use pattern

1. Observe the current tab.
2. Act through browser CDP.
3. Inspect DOM/page state or observe again.
4. Only claim success after state changed.

Do not use desktop input when browser CDP can do the job more directly.
