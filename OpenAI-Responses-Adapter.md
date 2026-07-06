# OpenAI Responses Adapter

`openai-responses.py` is the OpenAI source process used by the default turn.

```kdl
respond source="$python" {
  in {
    args "./openai-responses.py"
    stdin {
      context      $context
      cwd          $cwd
      loop-dir     $loop-dir
      instructions @Instructions
    }
  }

  out {
    reasoning ?reasoning
    response  ?response
    circuitry ?circuitry
  }
}
```

Config lives beside it in `openai-responses.kdl`:

```kdl
base-url "https://api.openai.com/v1"
model    "gpt-4o"
api-key  "sk-..." // Optional. Defaults to "local" if omitted.

// Optional inference parameters
temperature      0.7
max-tokens       4096
```

## Operation

The adapter maps standard chat completions to KDL output:

1. **System Prompt construction**: The adapter receives `cwd` and `loop-dir` in stdin and prepends them as a "Runtime Context" block to the user-supplied `@Instructions` text.
2. **Native Tool Calling**: The adapter passes a native OpenAI tool definition `circuitry` to the completions API:
   - Tool Name: `circuitry`
   - Parameter: `kdl` (string)
3. **Stream Processing**: Standard completions stream reasoning chunks (captured as `reasoning` output) and content chunks (captured as `response` output).
4. **Tool Call extraction**: If the model invokes `circuitry(kdl="...")`, the adapter extracts the KDL string and outputs it in the `circuitry` KDL block.
5. **KDL Auto-wrap / Recovery**: If the model invokes `circuitry` but passes a plain bash command (or invalid KDL), the adapter automatically extracts the command and wraps it into a clean, valid KDL document that runs the command via `shell.py`.

The adapter itself does not execute shell commands or write database packets; it only calls the OpenAI API and translates responses to the Zinc loop.
