# Design guide

Zinc's on-demand package-design guide is [`design.md`](https://github.com/darkhorseprojects/zinc/blob/main/design.md). Its Program returns `{ guide = document.Design.Guide }`, so generated Lua can discover it through `package.loaded` and load it with `require("design")` only when package-design work requires it.

The guide begins with the practical job, expected result, authority, failure behavior, and acceptance checks rather than a framework or template. There is no Builder object, questionnaire API, template API, or automatic guide concatenation.
