# What to take away from Part 1 {#_1}

When an answer is wrong, reconstruct what the model actually saw. A question about store pickup might have received a wrong answer because a document was out of date, the right passage was lost while assembling the context, or generation went wrong despite good evidence. Each cause calls for a different check.

[Part 2](#llamacpp) follows the choice of a continuation. Even with identical inputs, it matters which continuations are allowed, how the next token is selected, and when generation stops.

---
