# OpenAI Responses Adapter

`openai-responses.py` is the OpenAI source process used by the default turn.

```kdl
respond source="$python" {
  in {
    args "./openai-responses.py"
    stdin {
      context $context
      cwd $cwd
      store $store
      loop-dir $loop-dir
      instructions @Instructions
    }
  }

  out {
    reasoning ?reasoning
    response ?response
    circuitry ?circuitry
  }
}
```

Config lives beside it:

```kdl
base-url "https://api.openai.com/v1"
model "gpt-5.1-codex-mini"
```

The adapter does one job: OpenAI Responses API output to KDL stdout.

It may output:

```kdl
reasoning "..."
response "..."
circuitry #"..."#
```

Plain text becomes `response`. JSON with `reasoning`, `response`, or `circuitry` is normalized. Raw Circuitry text becomes `circuitry`.

The adapter does not run shell commands. It does not generate shell wrappers. It does not write packets. It does not own the loop. It only calls OpenAI Responses and writes KDL stdout.
