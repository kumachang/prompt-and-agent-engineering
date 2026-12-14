# Why order can change the answer and how to diagnose an error {#3-llm}

Start with [variants A and D](#2). If you are jumping straight to the numbers, a [logprob](#20-token-probability-log-probability) is the logarithm of the probability of the next token. You can read the table without running a server.

Before generating the first answer token, the model receives the entire prompt that fits in its working context. In a causal transformer, each prompt position can use earlier accessible positions. Reordering words changes both their positions and which words precede them. The next-token scores can therefore change even when the words themselves are identical.

During prompt processing (prefill), a causal mask allows multiple positions to be computed in parallel. During generation, the KV cache reuses keys and values already calculated. A rule late in the prompt is available when the answer is generated. Caching by itself does not predict which label the model will favor.

## What did the model see? {#5-attention-}

In ordinary attention, each head computes weights over the positions available to it for a given query position. After softmax, the weights in that row sum to one. Another head, layer, or position has its own distribution. Weights are calculated for each query, including the positions at which the model generates the answer.

It is misleading to say that “the data used up the budget before the model read the rule.” Context length is a real hard limit. If truncation removed an early block, the model really cannot see it. Record the final templated prompt and count its tokens before interpreting a result. [Scaled dot-product attention](https://arxiv.org/abs/1706.03762)

## Diagnosing a wrong label {#6_1}

For `Famous person: YES` the expected value is Boolean `false`. The application displayed “allowed.” Check the actual model input after templating and truncation, then inspect the raw response before application processing.

```{.text .ascii-diagram role="img" aria-label="If the field or rule is missing, inspect input assembly. Check the raw JSON and label type. Boolean true is a classification error. For false, investigate the application."}
Did the YES field and the rule reach the model?
  +-- no --> check the template and truncation
  v yes
Does the raw response parse as JSON?
  +-- no --> unparseable response
  v yes
Value of can_be_used
  +--> missing field or wrong type (e.g. "false") --> schema error
  +--> true  --> false approval
  +--> false --> correct label, check the application
```

Valid JSON can contain either the string `"false"` or the Boolean `false`. Check the type of `can_be_used`. If the label is correct, trace how the application parses the response and displays the decision. If the model returned Boolean `true` against the rule, check whether the error recurs on labeled pairs differing only in the blocking feature.

A single answer cannot establish the cause. When comparing prompts, check what else changed along with block order.

## What might have influenced the result? {#4}

<span id="41-recency-bias"></span>**Position of the evidence.** *Lost in the Middle* studied answering questions over multiple documents and looking up values by key. For several models, performance fell when the relevant passage was in the middle of a long input. The experiment varied the position of evidence needed for the answer. It does not establish an optimal instruction order for a short classifier. [Liu et al., Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

<span id="42-instruction-locking"></span>**Rule priority.** “Consider whether the person is famous” leaves room for interpretation. “If the person is famous, always return `false`” specifies one expected label. Subsequent text can still influence the answer. Test compliance on a pair of records that differ only in that feature.

<span id="43-signal-majority-effect"></span>**Neighboring fields.** In the moderation example, `Violence: NO` and `Nudity: NO` are consistent with allowing publication, while `Famous person: YES` requires rejection. Counting fields does not determine rule priority. Add potentially irrelevant fields one at a time to otherwise identical records and compare the results with the expected labels.

### Descriptions and fields {#44-vs-framing-effect}

<span id="a-narrative-framing"></span>Suppose a description says, “The photograph shows a famous person.” <span id="b-structured-framing"></span>A confirmed description can support `Famous person: YES`. If the source says only “possibly a famous person,” preserve that uncertainty when extracting fields. See the [classification template](#11_1).

<span id="45-anchor-effect"></span>**The beginning and end of a request.** For a short classification task, one convenient starting point is the rule followed by one record. For questions over long documents, Anthropic recommends placing documents first and the task or question near the end for Claude. Try both on your own data. When comparing block order, swap blocks within a single message and keep system/user roles fixed. [Anthropic’s long-context guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#long-context-prompting)

## When token-level diagnostics help {#7_1}

If final labels don’t explain an error, compare the scores at the first point where the candidate continuations diverge.

Suppose the application requests an object with just the field `can_be_used`. In both variants, compare continuation scores after exactly the same response prefix, such as `{"can_be_used":`.

### Step 1. Data before the rule {#_12}

Record the exact input and output. If the runtime returns log probabilities, locate the first token where the valid continuations `true` and `false` differ. Account for the space after the colon and the tokenizer used by this model.

### Step 2. Rule before the data {#_13}

Swap only the complete blocks. Supply the same response prefix and compare scores for the same continuations. Adding the conditional log probabilities gives the log probability of one particular token sequence. Several sequences can represent the same JSON value, for example with and without a leading space.

**Where A and D diverged.** In the [control run](#2), both prompts included the explanation and the field `Famous person: YES`. The rule required `false`. To measure token scores separately, we repeated the requests with [the same Qwen3.5-4B Q6_K model and llama.cpp build `8642541`](#prompt-order-reproduction). The first five tokens in both responses formed `{"can_be_used":`. The sixth token differed.

The table shows two candidates from `completion_probabilities[5].top_logprobs`. The symbol ␠ marks a leading space that belongs to the token. Values are rounded to three decimal places.

| Block order | logprob of `␠true` (ID 804) | logprob of `␠false` (ID 867) | Answer |
| --- | --- | --- | --- |
| A. Data → rule | −1.470 | −1.953 | `true`, incorrect |
| D. Rule → data | −2.246 | −0.421 | `false`, correct |

**Reading the scores.** Here logprob is the natural logarithm of the next token’s probability. The closer the score is to zero, the more likely the token. In A, `␠true` led. After the swap, `␠false` took the lead in D. Its probability rose from `exp(−1.953) ≈ 14.2%` to `exp(−0.421) ≈ 65.6%`.

These scores come **before filtering**. Other tokens, including different whitespace variants, carry some of the probability mass, so the two probabilities need not sum to 100%. With greedy decoding, 65.6% does not mean that 66 out of 100 runs will reject the record. We check the rejection against the rule for that record.

**Repeating the measurement.** Keep the server from the [control run](#prompt-order-reproduction) running. Save this code as `compare_scores.py` alongside the request files and run `python3 compare_scores.py`. Setting `n_probs=10` requests up to ten candidates per step. Setting `post_sampling_probs=False` requests scores before the samplers run. [llama-server response format](https://github.com/ggml-org/llama.cpp/blob/8642541b255bfb5dc39cd351a178be09013a55d6/tools/server/README.md#L618-L676)

```python
import json
from pathlib import Path
from urllib.request import Request, urlopen

def run(name):
    body = json.loads(Path(name).read_text(encoding="utf-8"))
    body.update(n_probs=10, post_sampling_probs=False)
    request = Request("http://127.0.0.1:8080/completion",
                      data=json.dumps(body).encode(),
                      headers={"Content-Type": "application/json"})
    with urlopen(request, timeout=120) as response:
        return json.load(response)["completion_probabilities"]

a, d = run("A-YES.json"), run("D-YES.json")
for i, (left, right) in enumerate(zip(a, d)):
    if left["id"] != right["id"]:
        print(i, repr("".join(t["token"] for t in a[:i])))
        for name, step in [("A", left), ("D", right)]:
            print(name, repr(step["token"]))
            for t in step["top_logprobs"]:
                print(t["id"], repr(t["token"]), round(t["logprob"], 3))
        break
else:
    print("No differing token in the positions compared.")
```

The script finds the first differing token ID and prints the index, shared response prefix, chosen tokens, and candidates for each request. The index was 5 in this run. Different tokenization can change it. If a candidate is missing, increase `n_probs`. A token outside the top ten can still have a nonzero probability.

### Moving to another model {#12}

Parameter count alone does not determine where to put the rule. Instruction training, chat template, tokenizer, input length, and decoding method all affect the result. For mixture-of-experts models, also distinguish total parameters from parameters active per token.

When porting the prompt, repeat the paired comparison on the same labeled set. Save the results in a Markdown log, for example `md_protocols/20261210T093000Z-prompt-order-eval.md`. Record the exact model and revision, quantization, template, and settings. Compare false approvals and false rejections separately. State conclusions about order for the models and conditions you actually tested.
