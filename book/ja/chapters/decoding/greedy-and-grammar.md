# 11. How greedy decoding works with GBNF {#11-temperature00-top_k1-grammar}

A GBNF grammar specifies the permitted form of a response. At each step it allows only continuations consistent with its rules. Work through the diagram on paper. To run it, use the [sample request and local server](#104-json-gbnf).

Suppose the grammar allows `code` to be `red` or `blue`. A token’s numerical score before conversion to a probability is called a logit. Suppose the token starting `green` has the highest logit. The grammar rules it out. Greedy decoding takes the highest-scoring valid token.

```text
root ::= "{\"code\":\"" ("red" | "blue") "\"}"
```

Inside a string, each new token is checked against the characters already emitted, taking tokenization into account. A whole word’s probability may depend on several steps. Neither greedy nor ordinary random sampling examines the whole tree of future answers.

```text
already generated: {"code":"
  ├─ g…  score 8 → grammar excludes it
  ├─ b…  score 6 → best valid candidate → continue toward blue
  └─ r…  score 4 → valid but lower-scoring
```

This is an illustrative step in which each candidate starts a word with the indicated letter. Completing the JSON still requires the rest of the value, a closing quote, and a brace.

In the [complete request](#104-json-gbnf), the grammar works with `temperature = 0` and `top_k = 1`. Try reducing `n_predict` to 1. A token limit can cut off a valid prefix before the object closes, even though every emitted token was allowed.

In the recorded CPU run (`llama-server`, commit `8642541`, `Qwen3.5-4B-Q6_K.gguf`), a limit of 32 produced `{"code":"blue"}` with `stop_type = eos`. At a limit of 1, the same request produced the two characters `{"` with `stop_type = limit`. One token can contain several characters.

**First steps · 5/5** · [Start the core course](#i) · [Return to reading paths](#-)
