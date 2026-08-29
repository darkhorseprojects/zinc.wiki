# Configuration

`zinc.md` contains the complete operator configuration. Modules receive the unchanged root table.

Important groups:

- `store`: `false` or a package-relative database filename;
- `cygnet`: the self-contained generated index;
- semantic language, depth, attention cutoff, and term limits;
- chronological, retrieval, stored-record, and model-request byte limits;
- chat and rerank endpoint/model records;
- Portable Agents host roots, origins, variables, commands, and operation limits.

The Program constructs PA host capabilities, models, optional Store/Cygnet/retrieval, and one run loop. Markdown is operator-authored. Reusable behavior stays in `src/*.lua`.
