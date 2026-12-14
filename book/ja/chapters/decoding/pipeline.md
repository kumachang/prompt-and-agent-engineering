# 1. How decoding works {#1}

## 1.1 The generation pipeline {#11}

At each step, the model returns **[logits](#logits){.term-link}**, scores for the candidate tokens. Three operations matter during generation:

1. Apply biases and any configured score transformations, such as a repetition penalty.
2. If a [grammar](#4-grammar-gbnf) is active, permit only a token compatible with the prefix already generated.
3. Select the next token, update the state, and check the stopping conditions.

**Example of a mask.** Suppose a grammar permits a digit at this position. The mask excludes invalid continuations and the decoder chooses among the remaining tokens. Stages that need probabilities use softmax.

**Further study.** The llama.cpp common sampler can also check a single selected token first. If the grammar rejects it, the sampler restores the scores, applies a mask to the entire set and selects again. [Selection and resampling implementation](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

```text
logits → ordinary filter chain and selection ─┐
       ↘ separate Mirostat branch and selection ─┴→ candidate → grammar check
                                                       ├─ allowed  → accept
                                                       └─ rejected → apply the mask and select again
```

The diagram shows validation after a candidate is proposed. If the mask is applied first, selection starts among valid continuations.

## 1.2 The sampler chain {#12-sampler-chain}

In the revision examined here, the default ordinary chain has the following order. Names match the `--samplers` option.

```text
penalties → dry → top_n_sigma → top_k → typ_p → top_p → min_p → xtc → temperature
```

[Top-N-Sigma](#top-n-sigma) uses the spread of the logits. `typ_p` denotes typical sampling. Some stages have no effect at their default settings, for example DRY with a zero multiplier. The application can change the order, model settings can override values, and Mirostat uses a separate branch. [Default order and values](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h#L235-L284)

**Why does order matter?** Dividing by a positive temperature T preserves rank, so [top-K](#22-top-k) keeps the same candidates, all else equal. [Top-P](#23-top-p-nucleus-sampling) depends on cumulative probability. After candidates are removed, the remaining probabilities are normalized to sum to one.

Suppose probabilities are 0.60 and 0.40 at T = 1. Set top-P to 0.70 and compare two orders.

| First step | Second step | Survivors |
| --- | --- | --- |
| T = 0.25 changes probabilities to about 0.835 and 0.165 | The leader alone reaches 0.70 | One token |
| Top-P = 0.70 needs both tokens because 0.60 < 0.70 | T = 0.25 changes the probabilities of the selected tokens | Two tokens |

Given the probabilities at T = 1, raise each to the power 1/T for the new temperature T > 0 and divide by the sum of those powers. At T = 0.25 the leader gets `0.6⁴ / (0.6⁴ + 0.4⁴) ≈ 0.835`.

---
