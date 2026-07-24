# Environment

Environment is a sealed Markdown policy module over Circuitry's native filesystem, HTTP, process, and system modules. Open documents receive only:

```text
guide
files
http
shell
```

File rows configure roots and read/read-write access. HTTP rows configure normalized origins. Shell rows select the executable and arguments for each platform. Variable rows explicitly copy values into a cleared process environment.

Commands use literal Allow and Deny headers. Deny wins. A nonempty Allow list requires a match. Empty Allow permits commands not denied. A header matches exactly or when followed by whitespace.

```text
Allow: git
Deny:  git push

git status → allowed
git push   → denied
```

This policy is not an OS sandbox. The process account, container, mounts, and VM remain the hard authority boundary.
