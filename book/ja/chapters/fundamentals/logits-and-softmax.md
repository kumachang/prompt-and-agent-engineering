# From logits to probabilities {#logits-softmax}

## Logits {#logits}

After [attention](#8-attention-self-attention) and the other transformations, the model uses the representation at the last position to compute **logits**, one score per token in the vocabulary.

A vocabulary of 32,000 tokens gives 32,000 scores. Negative scores are allowed. For example, with scores of −1 and −4 the model favors the first token.

!!! analogy "Everyday analogy"
    Judges have penciled in scores of 9.5, 3.2 and −1.7. The leader is clear. To draw a winner at random based on those scores, first convert them to probabilities.

[Softmax](#softmax) turns finite logits into probabilities that sum to 1 and preserves the ranking of candidates. During generation, [temperature](#21-temperature), [logit bias](#71-logit-bias), and [repeat penalty](#51-repeat-penalty) can change the logits themselves. The [order of operations](#12-sampler-chain) depends on the configuration.

## Softmax {#softmax}

Softmax turns finite [logits](#logits){.term-link} into **probabilities** that are positive and sum to 1.

```
P(token_i) = exp(logit_i) / Σ exp(logit_j)
```

A higher logit gives a higher probability. The difference between logits determines the ratio of probabilities. Adding 7 to every logit multiplies the numerator and every term in the denominator by the same factor, `exp(7)`. It cancels out, leaving the probabilities unchanged.

For T > 0, temperature scaling divides the scores by T. With a fixed set of candidates, T < 1 strengthens the leaders’ advantage and T > 1 flattens the distribution. As T approaches zero, mass concentrates on the maxima. In ordinary llama.cpp decoding, T = 0 switches to greedy selection.

In the default llama.cpp chain, temperature comes after top-P. Moving it before the filter can change which tokens survive. [Numerical example](#12-sampler-chain)

```text
text → tokenizer → IDs → vectors → model layers → next-position logits
                                                       ↓
                              constraints and score transformations in the active runtime
                                      ├─ greedy → maximum-scoring candidate
                                      └─ sampling → distribution → random draw
                                                       ↓
                            selected ID → text continuation → next step
```

Greedy decoding only needs to compare scores, because softmax preserves their order. Random sampling needs probabilities. For filter order and probability recalculation, see the [runtime-specific chain](#12-sampler-chain).
