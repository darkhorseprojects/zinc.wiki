# Builder

Builder turns a practical job into a small Portable Agent package. It is guidance and source generation, not a privileged execution path.

It establishes:

- trigger, input, and useful result;
- a realistic request and ideal response;
- file, HTTP, and shell authority;
- confirmation boundaries;
- durable Memory and actor isolation;
- failure behavior, dependencies, platforms, and acceptance checks.

Builder never invents credentials, paths, permissions, or destructive actions. Operator prose and policy stay in Markdown; reusable behavior belongs in Lua. Generated Lua must inspect `_G`, `args`, and each capability it uses. A generated document may return any `dkjson`-encodable value.
