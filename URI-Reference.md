# URI Reference ◌

Zinc URIs expose store facts and package navigation.

## ◌ Store

```text
zinc://packages
zinc://packages/<package>
zinc://packages/<package>/manifest/<path>
zinc://packages/<package>/files/<relative/path>

zinc://fragments
zinc://fragments/<fragment>

zinc://heads
zinc://heads/<head>

zinc://config
zinc://config/<key>
```

## ↯ Read

```bash
zn read zinc://packages/openai-responses/manifest/software/responses
zn read zinc://packages/openai-responses/files/software/responses.py
zn read zinc://fragments/<fragment>
zn read zinc://heads/<head>
zn read zinc://config/defaults.run
```

## ▣ Inspect

```bash
zn inspect zinc://packages
zn inspect zinc://packages/openai-responses
zn inspect zinc://fragments
zn inspect zinc://heads
zn inspect zinc://config
```

## ⟡ Output meaning

```text
fragments/<fragment>  exact result bytes
heads/<head>          pointed fragment id
config/<key>          opaque value bytes
packages/.../files    package file bytes
packages/.../manifest scalar manifest node text
```

Zinc does not use URIs to execute package behavior. URIs only expose facts and navigation.
