# 5. Controlling repetition {#5}

Three penalties use token history within a specified window. They can affect even greedy decoding if they change the ranking before the maximum is selected.

## 5.1 Repeat Penalty {#51-repeat-penalty}

**Before you start.** The snippet below shows part of a calculation. To run it in Python 3, put `token, recent_tokens, logit, penalty = 7, [7, 9], -3, 1.2` before it and `print(logit)` after it. Then replace 7 in the list with 8 and see whether the penalty still applies.

| Parameter | Type | Neutral default |
| --- | --- | --- |
| `repeat_penalty` | float | 1.0 |

For a token in the history window, divide a positive logit by the penalty and multiply a negative logit by it. A factor greater than one lowers the score in both cases.

```python
if token in recent_tokens:
    logit = logit / penalty if logit > 0 else logit * penalty
```

For example, with a factor of 1.2, a logit of 3 becomes 2.5 and −3 becomes −3.6. If another candidate has a logit of 2.8, the penalty can change the winner even at top_k = 1. [Penalty implementation](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp)

| repeat_penalty (p) | Effect |
| --- | --- |
| 1.0 | Disabled |
| 1.0 &lt; p ≤ 1.1 | Mild repetition suppression |
| 1.1 &lt; p ≤ 1.3 | Common tuning range |
| p &gt; 1.3 | Aggressive suppression that can disrupt the output |

> For structured output, start with `repeat_penalty = 1.0`. The penalty applies to token IDs. A colon on its own and a colon joined to a quotation mark in JSON can have different IDs. A large penalty can discourage a required key from appearing again.

---

## 5.2 Repeat Last N {#52-repeat-last-n}

| Parameter | Type | Default |
| --- | --- | --- |
| `repeat_last_n` | int | 64 |

Sets the history window, measured in tokens, to which the repetition penalty applies.

With `repeat_last_n = 64`, the history contains up to 64 recent tokens. One word can occupy several positions in that window.

| repeat_last_n | Effect |
| --- | --- |
| 0 | Disabled |
| 64 | Standard window |
| 256+ | A wide window, catching repetitions farther apart |
| −1 | Use the working context size |

---

## 5.3 Presence Penalty {#53-presence-penalty}

| Parameter | Type | Example values |
| --- | --- | --- |
| `presence_penalty` | float | −0.5, 0, 0.5 |

The coefficient is subtracted from the logit **once** if the token has appeared in the window. Positive values lower the score, negative values raise it, and zero disables the effect. The [llama.cpp CLI at revision `7de1119`](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/arg.cpp#L2096-L2115) checks that both coefficients are finite. Individual APIs may impose their own limits.

```
logit[token] -= presence_penalty   (if the token appeared at least once)
```

---

## 5.4 Frequency Penalty {#54-frequency-penalty}

| Parameter | Type | Example values |
| --- | --- | --- |
| `frequency_penalty` | float | −0.5, 0, 0.5 |

The deduction is **proportional to the occurrence count** in the window. Suppose a token has appeared three times and its logit is 4. A coefficient of 0.5 gives `4 − 3 × 0.5 = 2.5`. A coefficient of −0.5 gives `4 − 3 × (−0.5) = 5.5`, encouraging repetition.

```
logit[token] -= frequency_penalty * count(token)
```

!!! analogy "Everyday analogy"
    At a copy shop each copy of a page costs two cents. One copy adds two cents to the bill and three add six. With a positive frequency penalty, each occurrence of a token likewise adds the same amount to the deduction. A presence penalty is like a one-time fee for the first copy of each distinct page.

### Comparing repeat, presence, and frequency penalties {#repeat-presence-frequency-penalty}

| Property | [repeat_penalty](#51-repeat-penalty){.term-link} | [presence_penalty](#53-presence-penalty){.term-link} | frequency_penalty |
| --- | --- | --- | --- |
| Method | Scale according to the logit’s sign | Subtract from the logit | Subtract penalty × occurrence count |
| Depends on count once the token has appeared? | No | No | Yes |
| When discouraging repeats | Reduce the appeal of a dish ordered before | Mark it “ordered before” | Add a charge for each prior order of the dish |

Start from neutral settings and vary one coefficient at a time. If several penalties are enabled, their effects combine according to the order of operations.

---
