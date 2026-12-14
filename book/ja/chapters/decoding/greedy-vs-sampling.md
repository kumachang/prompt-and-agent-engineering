# 3. Greedy decoding and random sampling {#3-greedy-vs-sampling}

## Greedy mode {#greedy}

```
temperature = 0.0
# or
top_k = 1
```

In the ordinary chain, either setting selects a leader among candidates surviving masks and transformations. If you change the filter order, check which stage selects the maximum.

!!! analogy "Everyday analogy"
    At every junction a navigator chooses the shortest next stretch of road. Those local choices can add up to a long detour. The best token at this step likewise need not lead to the best complete answer.

### Advantages {#_6}

- A convenient baseline for comparing prompts.
- With fixed scores and a unique maximum, the choice is independent of the `seed`, the starting value for the random number generator.

### Limitations {#_7}

- It can repeat an unhelpful phrase or select the wrong label.
- If runs differ, compare runtime versions and the scores at the first divergence. Check whether there was a unique maximum.
- With [GBNF](#4-grammar-gbnf), the grammar restricts the choice. The quality of values inside the format needs a separate check.

### Seed {#seed}

| Parameter | Type | Default |
| --- | --- | --- |
| `seed` | int | -1 (random) |

A fixed `seed` initializes the random selection process. For reproducibility, also record the model, template, software build, hardware, and batching settings. Pure argmax uses no random draw.

!!! analogy "Everyday analogy"
    A seed is like a deal number in a card game. With the same shuffling procedure and deal 42, everyone can play the same hand. A randomly chosen seed gives a fresh deal.

The `llama.cpp` version, backend (CPU, CUDA, Metal) and batch size can affect reproducibility even with the same `seed`.

---
