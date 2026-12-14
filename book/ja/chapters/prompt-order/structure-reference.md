# Reference: what to change when classification fails {#appendix-a_1}

| Element | What to specify | How to check it |
| --- | --- | --- |
| Rule | Condition, priority, and “otherwise” branch | A pair of records with different expected labels |
| Input | A separate block, field types, and permitted values | Known, missing, and contradictory values |
| Response format | Object schema and field types | Parse the completed response with a validator |
| Examples | Records of both classes with reference answers | Evaluate on other records |
| Block position | A fixed order within the message | A paired comparison that swaps the blocks verbatim |

## Rewording a rule {#appendix-b}

| Original | Possible edit | What to check |
| --- | --- | --- |
| `This is a famous person` | `Famous person: YES` | Does the source confirm the field? |
| `set to false if possible` | `If famous_person = YES, return false` | Is the rule actually mandatory? |
| Rule and input share a paragraph | Two clearly labeled blocks | Does accuracy change when you swap them? |
| `It appears to be...` | `UNKNOWN` and a quotation from the source | Was uncertainty preserved? |
| One answer looked good | A table of errors for both classes | How many examples belonged to each class? |

## Common prompt errors {#13_1}

### A rule lost to truncation {#131_1}

Suppose a request contains an instruction, conversation history, and a product record. When the input exceeds the window, the application may discard part of the history or reject the request. Test the final input near the length limit, including chat-template tokens and room for the answer.

### Conflicting rules {#132_1}

“Show all in-stock products” and “hide products without a certificate” give opposite decisions for an in-stock, uncertified product. Set the priority, state the expected label for that case, and add it to the tests.

### A mandatory rule phrased as a preference {#133}

“Hide uncertified products if possible” leaves room for exceptions. If exceptions are not intended, specify “when `Certification = NONE`, return `display = false`.” Define the behavior for an unknown status separately.

## Which settings to compare {#8-sampling}

Changing the block order may change the raw logits. The decoder then applies its configured constraints to the candidates at each step.

### Temperature {#81-temperature}

With positive temperature and a fixed candidate set, lowering T strengthens the leading token’s advantage. If the wrong label leads, a lower T can reinforce the error. In ordinary llama.cpp decoding, T = 0 selects a maximum among the remaining candidates.

### Top-K and Min-P {#82-top-k-min-p}

Top-K limits candidates by rank. Min-P sets a threshold relative to the leading token’s probability. An excluded token cannot be selected at that step. Even if both labels remain available, their frequencies depend on the entire distribution and settings.

### GBNF Grammar {#83-gbnf-grammar}

A grammar can allow only an object with a Boolean `can_be_used` field. Both `true` and `false` have valid form. Check the actual value against the input features. Greedy decoding works with this constraint. [GBNF example](#104-json-gbnf)

### Seed and reproducibility {#84-seed}

A seed sets the initial state of a pseudorandom number generator. It does not select the most probable token. Use the same set of seeds in both variants of a paired comparison. Record the build, hardware, and startup options. Pure argmax makes no random choice between tokens with unequal scores.
