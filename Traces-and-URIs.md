# Traces and URIs

Zinc records each run as inspectable DB state.

```text
zinc://runs/<run_id>
zinc://runs/<run_id>/plan
zinc://runs/<run_id>/parts/<part_path>
zinc://runs/<run_id>/values/<value_name>
zinc://runs/<run_id>/reasoning/<part_path>
zinc://runs/<run_id>/artifacts/<part_path>/response/raw
zinc://runs/<run_id>/actions/<seq>/stdout
zinc://packages/<name>
zinc://packages/<name>/<asset_path>
zinc://docs/<doc_id>/source
```

Use:

```bash
zn inspect zinc://runs/<run_id>
zn read zinc://runs/<run_id>/values/answer
```

Dot notation is the same navigation rendered for prose or tabular contexts:

```text
runs.<run_id>.values.answer
packages.openai-responses.shapes.short_answer
```
