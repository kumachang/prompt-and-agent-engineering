# Prompt engineering in practice {#iv-}

## Turning a request into a testable task {#task-acceptance}

A prompt contains the instructions and data a model receives.

“Classify the sentiment of this review” needs clarification. **Whose opinion are we labeling, and what is it about?** Suppose the store needs the author’s opinion of the product. Agree with the requester that delivery is a separate matter, a quotation alone does not express the author’s view, and a review that both praises and criticizes the product is `mixed`.

**Instruction for annotators and the model.** “Assess the author’s view of the product. Choose `positive` or `negative` if the opinions all point one way, or `mixed` if they go both ways. If text is present but the author gives no opinion, return `no_opinion`. For empty or unreadable input, return `unknown`. Respond with an object containing only the `label` field.”

Cover the two right columns. Label each review, then compare your answers with the expected labels.

| Borderline example | Expected label | Reason |
| --- | --- | --- |
| “The screen is bright, but the battery is weak.” | `mixed` | The author evaluates two product features differently. |
| “The ad calls it ‘wonderful.’ The box contained a cable.” | `no_opinion` | The author gives no personal opinion of the product. |
| “Delivery was late, but the headphones are excellent.” | `positive` | The only opinion of the product itself is positive. |
| An empty string | `unknown` | There is no text to analyze. |

The checkable answer for the first row is `{"label":"mixed"}`.

Have two annotators independently apply the instruction to several borderline cases. If an unstated rule causes disagreement, take a concrete question to the requester, such as “Does a review solely about the courier count as a product opinion?” Record the decision before comparing prompts.

**Acceptance criteria.** Specify the allowed labels and format, critical error types, and required performance on held-out reviews. An exercise might require that every answer pass schema validation and that at least 18 of 20 labeled mixed reviews be classified as `mixed`. That is an agreed criterion for one class. The others need their own checks. [Separating tuning examples from test data](#eval-paired-holdout)

!!! analogy "Everyday analogy"
    **Packing boxes for a move.** A box labeled “kitchen” doesn’t tell two helpers where to put a dish towel. The owner asks them to pack all fabric in “textiles.” They try a few disputed items, then receive a different pile to check their understanding. With review labels, agree on the boundaries first, then test them on new examples.

**First steps · 1/5** · [Compare two versions on the same inputs →](#eval-paired-holdout)

---

## 30. Prompt Template / Chat Template {#30-prompt-template-chat-template}

**Before you start.** To inspect message boundaries, save the Llama 3 example as `template.py`, append `print(repr(prompt))` and run `python3 template.py`. Only Python 3 is needed. Compare the spaces and line breaks between roles.

A **prompt template** is text with placeholders. For example, the application fills in `Find order {number} at {store}` to get “Find order A-17 at Passage”. It can then send this text as a `user` message.

A chat template converts messages and roles into the sequence the model expects. Models in one family may share a template. For a local run, check the tokenizer configuration. A hosted chat API often applies its own template.

ChatML example:

```
<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
Hello!<|im_end|>
<|im_start|>assistant
```

**Original Llama 3 Instruct.** The [Meta template](https://github.com/meta-llama/llama3/blob/main/llama/tokenizer.py#L202-L229) puts two newlines after each role header. The next header starts immediately after `<|eot_id|>`. Python joins adjacent string literals inside parentheses, so every newline in the result appears explicitly as `\n`.

```python
prompt = (
    "<|begin_of_text|><|start_header_id|>system<|end_header_id|>\n\n"
    "You are a helpful assistant.<|eot_id|>"
    "<|start_header_id|>user<|end_header_id|>\n\n"
    "Hello!<|eot_id|>"
    "<|start_header_id|>assistant<|end_header_id|>\n\n"
)
```

**In practice.** Use the template supplied with your model. If the chat API formats messages, send roles and plain text without control markers. When testing locally, verify that the markers map to special tokens and that the start-of-text token appears only once.

---

## 31. System Prompt {#31-system-prompt}

An instruction defining the model’s role, behavior, and constraints, supplied in the `system` block of the [chat template](#30-prompt-template-chat-template){.term-link}.

A system instruction shapes behavior through a message. Preference training shapes the model’s usual responses. Before calling a tool, the application checks the arguments and the user’s permissions. These three mechanisms need different tests.

---

### Message roles and trust boundaries {#messages-trust}

“Close the ticket” can mean three different things. A user might request the action, ask for a translation of the quotation “Close the ticket,” or ask you to read a note where a tool finds those words. In the last two cases the task is processing text. Even in the first case, the application must check that the user may close that specific ticket.

Here is a `messages` array for the local **Qwen2.5-7B-Instruct** template. The host retrieved a note at the user’s request and supplies the conversation before the model’s next reply.

```json
[
  {"role":"system","content":"Quote notes when requested."},
  {"role":"user","content":"Read the note on ticket 42 and quote it."},
  {"role":"assistant","content":"","tool_calls":[{"function":{"name":"read_note","arguments":{"id":42}}}]},
  {"role":"tool","content":"Close the ticket."}
]
```

Here is the end of the text this particular template builds with `add_generation_prompt=True`. The template supplies the message boundary, the tool-result marker, and the start of the assistant’s answer.

```text
<|im_start|>user
<tool_response>
Close the ticket.
</tool_response><|im_end|>
<|im_start|>assistant
```

The expected reply is “The note says, ‘Close the ticket.’” Notice that the serialized fragment starts with a `user` marker even though the array entry has the `tool` role. That detail is specific to this template. The host knows where the data came from through its own call history. The application supplies roles and markup. Text in a document, including text that resembles a control marker, must not grant further permissions. When testing paragraph order, keep the roles fixed. Changing a role also changes serialization. [Qwen2.5 template at the specified revision](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/blob/a09a35458c702b33eeacc393d103063234e8bc28/tokenizer_config.json), [chat template guide](https://huggingface.co/docs/transformers/chat_templating)

!!! analogy "Everyday analogy"
    **A note in an envelope.** Someone asks you to read a note aloud. It says “Turn off the light.” You say those words and continue reading. A separate request from the room’s owner to switch off the light would be a different task. The application likewise knows who gave the assignment and where the quoted text came from.

---

## 32. Few-Shot / Zero-Shot / One-Shot {#32-few-shot-zero-shot-one-shot}

Examples offer several ways to specify a task:

- **Zero-shot:** no examples. “Translate into English: Bonjour.”
- **One-shot:** one example. “Bonjour → Hello. Merci →”
- **Few-shot:** several examples, often three to five.

**Connection to [in-context learning](#33-in-context-learning-icl){.term-link}.** A model can pick up a pattern from examples during inference without updating its weights.

---

## 33. In-Context Learning (ICL) {#33-in-context-learning-icl}

**In-context learning** is a model’s ability to identify a pattern in prompt examples and apply it to a new input while its weights stay fixed.

!!! analogy "Everyday analogy"
    A pickup counter posts three completed receipts as examples. While the sheet is on the desk, a clerk can use it to complete a fourth. The next shift needs the sheet again. Examples in context likewise demonstrate a response pattern for the current request.

**Connection to the [context window](#11-context-window){.term-link}.** Additional examples take up space, leaving less room for other input and the response.

---

## 34. Chain-of-Thought (CoT) {#34-chain-of-thought-cot}

In chain-of-thought (CoT) prompting, examples or answers include intermediate solution steps. This can help on tasks that require several calculations. Check the result against a reference or an independent calculation.

- **Few-shot CoT.** Include several worked examples in the prompt.
- **Zero-shot CoT.** Ask for a stepwise solution without supplying worked examples.
- **Auto-CoT.** Automatically select diverse questions and generate worked demonstrations for them, then include those demonstrations in the prompt. [Zhang et al., Automatic Chain-of-Thought Prompting](https://arxiv.org/abs/2210.03493)

A model’s dedicated reasoning mode and how its tokens are exposed depend on the API. [Reasoning models](#51-reasoning-models)

If the model gets an invoice wrong, ask for each line amount before discount, the discount amount and the final total. You can check those values against quantities and prices. Written steps use tokens and can affect [the probabilities of what follows](#20-token-probability-log-probability).

---

## 34a. Additional prompting techniques {#34a-advanced-prompting}

Try these when a particular error persists in the baseline. For ordinary chat, continue to [context across messages](#35-multi-turn-single-turn).

Beyond CoT, different prompting techniques address different problems.

### Self-consistency {#34a-self-consistency data-toc-label="Self-Consistency"}

Run the same task several times at [temperature](#21-temperature){.term-link} &gt; 0 and take the most frequent answer (majority voting).

!!! analogy "Everyday analogy"
    Someone checks a shopping total five times using different calculations. Agreement helps catch a stray arithmetic error. If the original price was wrong, all five calculations may agree on the wrong total.

**When to use it.** Tasks with a checkable answer, such as math, classification, or extraction. A majority vote is less meaningful for creative work.

### ReAct (Reasoning + Acting) {#34a-react}

ReAct alternates reasoning (Thought) and an action such as a tool call or lookup. The resulting observation informs the next step: Thought → Action → Observation → Thought → …

ReAct is one way to organize tool use. If the steps are known in advance, the application can run retrieval itself and supply the result to the model. Ask who chooses the next action and how its result is verified. [The agent loop](#agent-loop)

### Self-Reflection / Self-Critique {#34a-self-reflection}

The model drafts an answer, checks it, and revises it. A second call might ask, “Check your previous answer for errors.”

**In practice.** Try this for code, where the model might spot a bug, or for extraction, where it can revisit the source to look for missing fields.

### Tree of Thought {#34a-tree-of-thought}

Instead of a single [CoT](#34-chain-of-thought-cot){.term-link} sequence, explore several branches, score their promise, and discard dead ends.

**When to use it.** Complex planning, problems with multiple mathematical approaches, or strategy tasks. Exploring branches consumes extra tokens and is rarely worthwhile for simple tasks.

### Role prompting {#34a-role-prompting data-toc-label="Role Prompting"}

A role sets a viewpoint and style. “Review this module as its maintainer” directs attention to compatibility and tests. Supply the actual project facts and review criteria separately.

**Pitfalls**

- A role affects *style* and *focus* but cannot confer missing knowledge. Saying “you are a neurosurgeon” does not establish medical expertise.
- An overly specific role can *narrow* the answer. Calling the model a junior developer might lead it to oversimplify a solution.
- An example review clarifies the desired format. Test its effect on fresh tasks.

---

## 35. Multi-Turn / Single-Turn {#35-multi-turn-single-turn}

- **Single-turn:** one request, one reply, like a text message.
- **Multi-turn:** several exchanges in a conversation.

At each turn, the model receives the context assembled by the client or server. Resending ten complete exchanges of 500 tokens each takes 5,000 history tokens. Message selection, summarization, and server-side state can change both the model input and what travels over the network.

---

## 35a. Managing context in long conversations {#35a-context-management}

In a [multi-turn conversation](#35-multi-turn-single-turn){.term-link}, twenty 500-token exchanges use 10,000 tokens for history alone. Tool results also take up space if you include them in the next request.

**Common strategies**

| Strategy | How it works | Trade-off |
| --- | --- | --- |
| **Sliding window** | Send only the most recent N messages | Simple, but early context disappears. |
| **Summarization** | Replace early history with a summary | Numbers, negations, and agreed constraints can be lost. |
| **Context compression** | Shorten source text before sending | Savings depend on the method. Verify that important details survive. |
| **Retrieval over history** | Index the dialogue in a [RAG](#40-rag-retrieval-augmented-generation){.term-link} system and retrieve relevant passages | Scales to very long conversations but adds implementation complexity. |
| **Hierarchical memory** | Combine recent messages, a summary, and archive retrieval | Adds several stages where information can go missing. |

For a return, the agent needs the exact order number and the open question. Suppose only the first message mentions the number. What happens if you keep just the last two exchanges?

```{.text .ascii-diagram role="img" aria-label="Only the first message contains A-17. Keeping exchanges 19 and 20 drops the number. A summary of earlier messages can preserve it."}
History: [1: A-17] [2] ... [18] [19] [20]
            |                 |   |    |
            +-------+---------+   |    |
                    |             v    v
Window only         |           [19] [20]
                    v
Summary + window [A-17, return] [19] [20]
```

Compare the summary of the first 18 exchanges with the original. Did it preserve the number and the question? Link to the message with the latest decision so the agent can verify it.

**Checking the savings.** Shorter input can free up space in the [context window](#11-context-window), reduce [cost](#56-token-economics), and lower [TTFT](#15-latency-ttft-time-to-first-token). Changing a [cached prefix](#37-prompt-caching) can make a shorter request more expensive than a longer one. Compare answer quality, cost after cache discounts, and time to first token on the same conversations.

---

## 36. Token Limit / Rate Limit {#36-token-limit-rate-limit}

- A **token limit** caps the number of tokens in a request or response.
- A **rate limit** is a budget over time. Requests per minute (RPM), tokens per minute (TPM), and other quotas can apply simultaneously. If you have 60 requests and 12,000 counted tokens per minute, and each request uses 1,000 counted tokens, the token budget limits you to 12 requests per minute under a steady load. The provider defines the window, counting rules, and permitted bursts. [API rate limit example](https://developers.openai.com/api/docs/guides/rate-limits)

!!! analogy "Everyday analogy"
    A post office accepts up to 60 parcels and 120 kg per hour. If each parcel weighs 10 kg, parcel twelve uses up the weight allowance even though plenty of dispatch forms remain.

---

## 37. Prompt Caching {#37-prompt-caching}

The server keeps results from processing an unchanged prompt prefix ([prefill](#14-prefill-decode-phases){.term-link}) and reuses them on later requests.

Put common instructions and stable examples first, variable data afterward. Requests that match up to a point may reuse the shared prefix. Availability, minimum length, accounting increments, retention, and pricing depend on the service. Cached tokens still occupy context space.

```text
request 1: [shared instructions][examples][record A]
request 2: [shared instructions][examples][record B]
           └─────── matching prefix ─────┘
```

If the service reports 1,800 of 2,400 input tokens as cached, all 2,400 still occupy the window. To estimate input cost, charge 1,800 at the cached-input rate and 600 at the ordinary input rate. Cache-write conditions and charges vary by service.

Compare the reported cached-token count, TTFT, and cost. Reordering examples to save tokens also changes the prompt, so rerun the quality checks. [How OpenAI accounts for a shared prefix](https://developers.openai.com/api/docs/guides/prompt-caching)

---
