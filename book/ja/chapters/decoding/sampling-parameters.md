# 2. Core sampling parameters {#2-sampling}

## 2.1 Temperature {#21-temperature}

| Parameter | Type | Range | Effect |
| --- | --- | --- | --- |
| `temperature` | float | 0.0–2.0+ | Scales [logits](#logits){.term-link} before token selection |

### Formula {#_2}

```
logits[i] = logits[i] / temperature
```

The formula applies to T > 0. As T decreases, probability mass over a fixed set of candidates concentrates near the maximum. At T = 0, llama.cpp uses greedy selection. At T > 1, the distribution is flatter than at T = 1.

### Behavior {#_3}

| Temperature | Effect with fixed logits and a fixed candidate set |
| --- | --- |
| 0 in ordinary llama.cpp decoding | Greedily select a maximum |
| Between 0 and 1, exclusive | Increase the leaders’ advantage |
| 1 | Preserve the original probability ratios |
| Above 1 | Reduce the differences |

Choose settings for classification, translation, or open-ended conversation using examples of that task. If only one token is allowed, adjusting temperature cannot change the choice.

## 2.2 Top-K {#22-top-k}

| Parameter | Type | Default | Disable with |
| --- | --- | --- | --- |
| `top_k` | int | 40 | 0 or -1 |

With positive k, the filter retains at most k available candidates. It cannot restore tokens already excluded.

| top_k | Behavior |
| --- | --- |
| 1 | Strict [greedy choice](#greedy-sampling){.term-link} (argmax) |
| 10–40 | [Sample](#sampling){.term-link} from a moderately sized shortlist |
| 100+ | Allow up to k candidates. How restrictive this is depends on the distribution and vocabulary. |
| 0 | Disabled |

> **In practice.** Top-K ignores the shape of the distribution. The same k can retain nearly all the probability mass of a sharply peaked distribution or only a small fraction of a flat one. Compare [Min-P](#24-min-p){.term-link} and [Top-P](#23-top-p-nucleus-sampling){.term-link}.

---

## 2.3 Top-P (Nucleus Sampling) {#23-top-p-nucleus-sampling}

| Parameter | Type | Default | Disable with |
| --- | --- | --- | --- |
| `top_p` | float (0–1) | 0.95 | 1.0 |

Sort tokens by descending probability and keep the **smallest leading set** whose cumulative probability reaches or exceeds `p`. Mask the rest.

| top_p | Effect |
| --- | --- |
| 1.0 | Leave the current set intact |
| 0.9–0.95 | Cover at least 90–95% of the current probability mass |
| 0.5–0.8 | Restrict the available continuations |
| &lt;0.5 | Filter aggressively |

### Top-P vs Top-K {#top-p-vs-top-k}

At top_p = 0.9, a leader with probability 0.95 clears the threshold on its own. A flat distribution may require many tokens. This assumes a minimum set size of one. In contrast, positive top-K sets an upper limit on the candidate count.

!!! analogy "Everyday analogy"
    To shortlist applications by votes, you can reserve five places, or take as many leaders as needed to cover at least 90% of the votes. Only the first rule tells you the maximum number of places in advance.

---

## 2.4 Min-P {#24-min-p}

| Parameter | Type | Default | Disable with |
| --- | --- | --- | --- |
| `min_p` | float (0–1) | 0.05 | 0.0 |

Min-P considers the candidates left by earlier filters. It keeps tokens whose probability is at least `min_p` times the highest probability in that set.

### Formula {#_4}

```
threshold = min_p * max(P(t) for t in candidates)
candidates = [t for t in candidates if P(t) >= threshold]
```

!!! analogy "Everyday analogy"
    A contest admits entries that scored at least half the winner’s points. If the winner scored 80, the cutoff is 40. If the winner scored 60, 30 is enough. Min-P likewise moves its threshold with the leader.

### Behavior {#_5}

| min_p | Effect |
| --- | --- |
| 0.0 | Disabled |
| 0.01–0.05 | Light filtering of low-probability candidates |
| 0.05–0.1 | Cutoff is 5–10% of the leader’s probability |
| 0.1–0.3 | More aggressive filtering |
| &gt;0.5 | At `min_p = 0.7`, tokens need at least 70% of the leader’s probability. Many may qualify when scores are close. |

> **Example.** At `min_p = 0.1`, a leading probability of 0.6 gives a cutoff of 0.06. With the same settings and a leader at 0.2, the cutoff is 0.02.

---

For other selection methods, see the [additional samplers reference](#additional-samplers).
