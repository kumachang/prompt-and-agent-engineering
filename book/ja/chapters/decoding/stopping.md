# 6. Length limits and stopping {#6}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `n_predict` | int | Maximum number of tokens to generate |
| `max_tokens` | int | Equivalent limit (OpenAI-compatible alias) |
| `stop` | string array | Stop sequences that end generation |
| `n_keep` | int | Tokens from the start of the prompt retained when the context shifts |

### Stop sequences {#-_1}

Stop sequences are checked **after** each token is generated. The server looks for the stop string in the generated text. A match can span token boundaries. Once found, generation stops. The stop string is **excluded** from the returned output.

**Choosing a stop string.** For example, `"\n\nUser:"` works if it marks the start of the next turn and never appears in the answer itself. Three backticks can stop generation at the opening code fence. If you need the code, choose a distinct end marker and test it on a response containing code.

The runtime handles end-of-generation tokens (EOS/EOG). The string literal `"</s>"` in `stop` means “look for these characters in the text.” In native `/completion`, distinguish stop reasons `eos`, `word`, and `limit`. [llama-server response fields](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

For a first reading, continue to the [example with two valid JSON values](#11-temperature00-top_k1-grammar). For an existing configuration, consult [repetition penalties and Mirostat](#7) and [context size settings](#8).
