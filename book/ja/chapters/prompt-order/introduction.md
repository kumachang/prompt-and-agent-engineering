# Part 3. How prompt order affects the answer {#llm}

## What are we comparing? {#_11}

A classifier sometimes allows a photo of a famous person to be published even though the rule prohibits it. Does putting the rule before the data change the result? For a first reading, follow the [four-way comparison](#2), the [working template](#11_1), and the [checklist](#14-).

To test the effect of order, give both versions the same photo descriptions. Keep the model, message roles, separators and rule text fixed. Swap only the rule and description blocks, then compare the two decisions for each photo.

## When to implement the condition in code {#1-llm}

If `famous_person` is known reliably and is the only reason to block publication, the application can compute `can_be_used = not famous_person`. The same input will always give the same answer. If the feature still has to be extracted from a description, the model can help there. Check separately which fact it extracted and which label the application assigned from that fact.

In the [next example](#2), we deliberately ask the model to apply the rule as well, so we can measure how sensitive its answer is to word order.
