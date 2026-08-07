# Environment

Generated code receives a small delegated operations table at `args.env`. It is policy enforcement, not an operating-system sandbox.

## Files

Configured roots are `read` or `read-write`. Zinc resolves canonical paths, rejects traversal and symlink escapes, bounds reads and listings with `store_bytes`, and bounds atomic replacement writes with `store_bytes`.

Available operations:

- `files.read(path)`
- `files.write(path, text)`
- `files.list(path)`

## HTTP

`http(options)` exists only when at least one origin is configured. Redirects are disabled. URL, method, headers, and body share the `store_bytes` bound; response headers and body share `store_bytes`.

## Shell

`shell(header, command)` exists only when shell headers are configured. The header must be whitelisted. It returns status, signal, stdout, and stderr; combined output is bounded by `store_bytes`.

Portable Agents' worker deadline is the outer hard execution bound.
