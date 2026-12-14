# 9. Parameter interactions {#9}

## 9.1 Combining parameters {#91}

**Before you start.** Review [top-P](#23-top-p-nucleus-sampling) and [min-P](#24-min-p). A calculator is enough for §9.1. After each cut, divide each surviving probability by the sum of the survivors.

| Combination | What happens in the ordinary llama.cpp chain |
| --- | --- |
| `temperature=0` and `top_k=1` | Either setting is sufficient to choose a leader in the standard order. |
| Greedy and [GBNF](#4-grammar-gbnf) | Choose the leader among valid continuations. |
| `top_k` and `top_p` | The first caps the count. The second keeps the shortest leading list with sufficient probability mass. |
| `top_k=1` and `repeat_penalty` | Applying the penalty before top-K can change the winner. |
| [Mirostat](#72-mirostat) and top-K/top-P | The Mirostat branch bypasses the ordinary chain. |
| Mirostat and a grammar | The grammar still determines validity. |
| `top_p` and `min_p` | The standard order, top-P → min-P, keeps the candidates that would pass both filters applied separately. |
| Penalties and JSON | A penalty can shift preferences among permitted continuations, including structural tokens. |

**Four tokens, two filter orders.** Suppose A, B, C, and D have probabilities of 0.50, 0.30, 0.15, and 0.05 respectively. Set [top-P](#23-top-p-nucleus-sampling) to 0.60 and [min-P](#24-min-p) to 0.40. Disable all other transformations and allow the list to shrink to a single token.

| Filter in isolation | How the cutoff works | Tokens left |
| --- | --- | --- |
| Top-P only | A has just 0.50. Together A and B reach 0.80, above 0.60 | A, B |
| Min-P only | The cutoff is 0.40 × 0.50 = 0.20. Both C and D fall below it | A, B |

Whichever filter goes first, A and B together retain 0.80 of the original mass. Divide both probabilities by 0.80 so they sum to 1 again. We get `P(A) = 0.625` and `P(B) = 0.375`. Which filter comes next?

In the [standard order](#12-sampler-chain), min-P goes second. Its cutoff is `0.40 × 0.625 = 0.25`. In reverse order, top-P goes second with a threshold of 0.60.

```{.text .ascii-diagram role="img" aria-label="Starting from A, B, C and D, either first filter retains A and B. After top-P, B clears min-P because 0.375 exceeds 0.25. After min-P, A alone reaches the top-P threshold with 0.625."}
                  A, B, C, D
                 /          \
          top-P = 0.60      min-P = 0.40
               |                  |
              A, B               A, B
               |                  |
          min-P = 0.40      top-P = 0.60
          B qualifies       A alone suffices
          0.375 >= 0.25     0.625 >= 0.60
               |                  |
               v                  v
              A, B                A
```

Look at B to see why. Its probability relative to the leader stayed the same, `0.30 / 0.50 = 0.375 / 0.625 = 0.60`. Renormalizing therefore leaves the min-P decision for B unchanged. Top-P uses cumulative mass, and once C and D are gone, A alone is enough.

## 9.2 Measuring the effect on answers {#92}

| Change | Immediate effect | What to measure on the task |
| --- | --- | --- |
| Lower a positive temperature | With fixed candidates, more mass goes to the leader | Fraction of correct labels and diversity of answers |
| Lower top-K or top-P | The available set shrinks when the cutoff takes effect | Whether needed alternatives disappear |
| Raise min-P | Raise the cutoff relative to the leader’s probability | Fraction of steps with only one candidate |
| Add a repetition penalty | Change scores for previously seen tokens | Unwanted repeats and preservation of required fields |

Measure coherence, factual accuracy, and classification accuracy on complete answers. No single parameter value determines those properties.

---
