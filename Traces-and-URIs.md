# Traces and URIs

Zinc records each run as inspectable state.

```text
zinc://run/<run_id>
zinc://run/<run_id>/plan
zinc://run/<run_id>/part/<part_name>
zinc://run/<run_id>/value/<value_name>
zinc://run/<run_id>/reasoning/<part_name>
zinc://run/<run_id>/artifact/<artifact_name>
zinc://package/<name>
zinc://package/<name>@<version>
```

Use:

```bash
zn inspect zinc://run/<run_id>
zn read 'zinc://run/<run_id>/value/$answer'
```
