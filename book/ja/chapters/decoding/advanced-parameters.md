# 7. Specialized parameter reference {#7}

## 7.1 Logit Bias {#71-logit-bias}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `logit_bias` | Array of pairs | In native `/completion`, `[token_id, bias]` adjusts a token’s score and `[token_id, false]` prohibits it. |

Applied **before [sampling](#sampling){.term-link}**, when logits are modified.

```
logit[token_id] += bias_value
```

| Bias | Effect | Everyday example |
| --- | --- | --- |
| Large positive | Raise the score of an allowed token | Put a product on prominent display |
| +5 to +10 | Strong preference | Promote the milk and discount it |
| +1 to +3 | Mild preference | Move the milk closer to the checkout |
| 0 | No change | Leave the shelf as it is |
| −1 to −3 | Mild suppression | Put the milk on a high shelf |
| `false` in the native API | Exclude the token | Take the item off the shelf |

IDs depend on the tokenizer. For example, `"logit_bias": [[123, -2.0]]` lowers the score of token 123. A word can span several tokens or have a variant that includes a leading space. [llama-server parameter format](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 7.2 Mirostat {#72-mirostat}

Mirostat uses feedback to adapt sampling. After generating a token, it compares that token’s surprise `−log₂ p` with a target average `tau` and updates its threshold. An average surprise of five bits per token corresponds to perplexity `2⁵ = 32`. This is a control target. A single short response can have a different average. [Basu et al., Mirostat](https://arxiv.org/abs/2007.14966)

| Parameter | Type | Purpose |
| --- | --- | --- |
| `mirostat` | int | Mode: 0 = off, 1 = v1, 2 = v2 |
| `mirostat_tau` | float | Target mean surprise, by default 5 bits per token |
| `mirostat_eta` | float | Adaptation rate (0.1) |

### Mirostat v1 vs v2 {#mirostat-v1-vs-v2}

- **v1** estimates the shape of the distribution and selects a candidate count k.
- **v2** filters candidates by the current surprise threshold and adjusts that threshold after the draw.

### Compatibility {#_10}

For `mirostat = 1` or `2`, the common sampler builds a separate “temperature → Mirostat” branch. The ordinary top-K, top-P, and min-P chain does not run in that branch. An active grammar still checks token validity. A strict constraint may leave a single choice. [Construction of the two branches](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

---

## 7.3 DRY (Don't Repeat Yourself) {#73-dry-dont-repeat-yourself}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `dry_multiplier` | float | Penalty multiplier (0 disables DRY) |
| `dry_base` | float | Base of the exponential penalty (1.75) |
| `dry_allowed_length` | int | Repeat length below which no penalty applies |
| `dry_penalty_last_n` | int | Lookback window |
| `dry_sequence_breakers` | Array of strings | A separator such as a newline ends a match. A separator can span multiple tokens. |

DRY detects **repeated sequences** (n-grams) and penalizes them exponentially. While [repeat_penalty](#51-repeat-penalty){.term-link} acts on individual tokens, DRY responds to **patterns of repetition**.

!!! analogy "Everyday analogy"
    An editor sees “why” several times on one page. It can belong in several different sentences. If the writer once again starts a long speech with “why on this particular day,” the repeated phrase now merits attention. DRY likewise takes the length of the repeated sequence into account.

Try representative texts. Does the setting curb unwanted repetitions while preserving necessary quotations and fixed expressions?

---

## 7.4 Penalties and newlines {#74-penalties-n-}

In the revision examined, the common CLI has no `no_penalize_nl` flag. If the format requires newlines, express them in the grammar. To stop DRY repeat tracking at a line boundary, use `dry_sequence_breakers`. This setting applies specifically to DRY.

---
