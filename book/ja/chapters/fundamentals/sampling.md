# Choosing the next token {#sampling}

[Logits](#logits) rank the candidates. Random sampling needs probabilities, which [softmax](#softmax) can compute after filtering.

## Greedy decoding and random sampling {#greedy-sampling}

A token is a piece of text, such as a word, part of a word or punctuation mark. At each step the model assigns scores to possible continuations. A filter can exclude some candidates. The decoder picks the next token from those that remain.

**Greedy decoding** takes the token with the highest final score. With fixed scores and a single leader the choice is unambiguous. In long texts this can lead to repetition.

**Random sampling** draws a token according to the final probabilities.

!!! analogy "Everyday analogy"
    Two dishes remain on the menu. If their final probabilities are 0.8 and 0.2, a random draw occasionally serves the second. With those same scores, greedy always serves the first.

**First steps · 4/5** · [Find out why the JSON was cut short →](#11-temperature00-top_k1-grammar)

## How filters affect the choice {#sampling_1}

Each filter works on the candidates that survived the preceding stages.

- **[Temperature](#21-temperature){.term-link}** changes how sharply the leaders stand out.
- **[Top-K](#22-top-k){.term-link}** retains at most the K highest-ranked tokens.
- **[Top-P](#23-top-p-nucleus-sampling){.term-link}** keeps the beginning of the probability-ranked list until it covers mass p, such as 0.95.
- **[Min-P](#24-min-p){.term-link}** excludes tokens whose probability is too small relative to the leader.
- **[Repeat penalty](#51-repeat-penalty){.term-link}** penalizes tokens that have already appeared.

Next, [compare two filter orders](#91) or [start writing a prompt](#task-acceptance).
