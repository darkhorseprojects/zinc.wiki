# Environment

`core/env.md` is sealed and captures Circuitry authority. It exports a smaller interface:

```text
guide
files.read/write/list/mkdir/remove
http.request
shell
profile
```

Anonymous tools are open code. They may import `@env` and use these closures, but cannot import `@authority`, open the private Database API, or inherit the Builder's seal.

## Files

The `Files` table declares roots as `read` or `read-write`. The default `.` root is the invocation working directory. Zinc reads its own profile through a private sealed path rather than exposing Agent state to generated tools.

Paths must be absolute after lexical normalization and remain under a configured root. The Environment rejects `..` escapes and any symbolic link encountered along the path. Writes do not create missing parent directories implicitly.

## HTTP

The `HTTP` table lists allowed origins. `http.request` accepts a URL, method, headers, body, and optional timeout. It rejects a URL before calling Lua-cURL unless the lowercased origin is configured. The result has `status` and binary-safe `body` fields.

## Shell

`Commands.Allow` and `Commands.Deny` are literal command headers. A header matches either the whole command or a prefix followed by a space. Deny wins. If Allow is nonempty, one Allow header must match.

```text
Deny: git push

git status             allowed when Allow is empty
git push origin main   denied
```

`shell(command)` uses the host shell through Lua's `io.popen`, captures combined output, and returns `{code, output}`.

## Profile

`profile()` reads `state/user.md`, projects it through Circuitry, and requires a nonempty `username` field. Zinc owns this file. Presentation layers may pass an explicit actor, but they do not create or edit the profile.

Environment policy is a Lua-level restriction, not an OS sandbox. The sealed module and its native dependencies have the process account's real rights. Use OS controls for hard confinement.
