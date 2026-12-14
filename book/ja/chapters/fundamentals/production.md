# Using models in production {#vi-modern}

For a first reading, start with the [comparison of two prompt versions](#eval-paired-holdout). The remaining sections are useful when choosing a model and releasing an application.

## 51. Reasoning Models / Thinking Tokens {#51-reasoning-models}

A reasoning model can spend additional tokens on intermediate work before its final answer. Whether those tokens are available depends on the interface. In thinking mode, for example, the DeepSeek API returns `reasoning_content` and `content` separately. Other APIs may expose only the answer or a brief reasoning summary. [DeepSeek API thinking mode](https://api-docs.deepseek.com/guides/thinking_mode/), [reasoning in the OpenAI API](https://developers.openai.com/api/docs/guides/reasoning/)

This distinction matters to the application. If a user requests JSON, parse the final-answer field. When measuring latency, include the time until that field starts arriving.

### Thinking budgets and reasoning controls {#51-thinking-budget}

Some interfaces specify a token budget, others offer effort levels or a mode switch. The supported values, their meaning, and their billing depend on the particular model. Zero is not a universal setting for disabling reasoning.

| What to vary | What to measure |
| --- | --- |
| A smaller and larger supported budget | Accuracy on the same tasks, time to answer, and token usage |
| Mode on and off, when both are available | Fraction of tasks solved, latency, and incomplete answers |
| Output-token limit | Whether enough room remains after intermediate tokens to deliver the final answer |

### When to use a reasoning model {#51-when-reasoning}

| Task | How to compare modes |
| --- | --- |
| Math and code | Check the final result by calculation or tests. Compare cost per solved task. |
| Planning | Specify constraints in advance and verify that the proposed plan meets them. |
| Extraction and classification | Start with the simpler mode. Check failures and ambiguous examples to see whether extra latency is justified. |

Specify the inputs, the task, and a verifiable result. A long explanation may differ from the computation that actually produced the answer. Often it is more useful to request a particular intermediate result you can verify, such as a formula or a quotation from a document.

---

## 52. Multimodal models {#52-multimodal}

A multimodal model can work with **more than one kind of input**, such as text and images. Which inputs it can accept directly depends on the model and interface. When you upload a PDF, the application may send page images, extracted text, or both to the model.

### How images become model inputs {#52-image-tokens}

A model receives numerical representations of an image. One model may account for a grid of patches, another for resized tiles at a particular detail level. Even the same screenshot can incur different costs. [Examples for OpenAI models](https://developers.openai.com/api/docs/guides/images-vision)

To estimate the cost of reading labels, start with one photo and a question about its small print. Compare the detail levels supported by your model version. Record the input dimensions, actual API usage, and whether the model read the product code correctly. That gives you an estimate for this camera and task.

!!! analogy "Everyday analogy"
    A wide shot can show a box’s color. To read its serial number you may need a close-up of the label. Processing cost depends on how the service handles the image. Choose a detail level at which the number is legible.

### Prompting for multimodal tasks {#52-multimodal-prompting}

When working with vision models:

- **Specify where to look.** “Extract the table in the upper-right corner of the image” gives more direction than “extract the data.”
- **Describe what to look for.** “This screenshot contains a code error. Find the affected line” directs attention to the code rather than the surrounding interface.
- **Specify the task in text.** The same label can supply a product code, price, or expiration date. Name the field and define the result for illegible text.
- **Account for limitations.** Vision models can misread small text, confuse digits, or miscount objects. For OCR tasks with demanding accuracy targets, test specialist OCR tools.

Before processing a batch, measure representative images at the intended dimensions, detail level, and model version. Use those measurements to [estimate cost](#56-token-economics).

### Beyond text and images: audio and video {#52-audio-video data-toc-label="Audio, video, and vision encoders"}

A service may accept audio directly or transcribe it and pass text to the model. For video, duration, frame sampling, resolution, and the audio track all matter. The model cannot see an event that occurs entirely between sampled frames.

Check the billing units for the exact version and compare the estimate with usage from a real request. Record model version, date, and sampling settings. There is no universal conversion from minutes of audio or video to text tokens.

---

## 53. Evaluation (Evals) {#53-evals}

**Evals** systematically assess prompts and model behavior on a set of test cases. [Benchmarks](#29-benchmark-mmlu-humaneval-gsm8k){.term-link} characterize models on standardized tasks. Evals can target *your particular system* and *the work its users need it to do*.

Testing the same records before and after a prompt change reveals which classes improved and which regressed. Save expected results, the evaluation revision, and examples of disagreements.

### Held-out data and paired prompt comparisons {#eval-paired-holdout}

Suppose you are choosing the block order for a support-ticket classifier. Use a **development set** to inspect errors, edit instructions, and select examples. Reserve a **holdout test** until you have chosen the final variants and success criterion. Keep messages from one customer about one ticket, along with near-duplicates, in the same split. Otherwise, a prompt can look good on cases you have already studied. To estimate performance on future tickets, hold out a later time period.

Run the same **regression set** before each release and add cases as you discover failures. For example, add yesterday’s ticket where the model mixed up two stores. It is worth checking on every change. Once the team has examined these failures and revised the prompt in response, those examples are familiar. Use previously unseen tickets for the final estimate.

```{.text .ascii-diagram role="img" aria-label="Revise the prompt on development data and rerun regressions. Use the holdout only after fixing both variants and the criterion. Test both on the same records."}
Split tickets by group, keeping near-duplicates together
  |
  +--> Development: revise the prompt <---+
  |          |                            |
  |          v                            |
  |    Regression checks pass? ----- no --+
  |          |
  |          v yes
  |    Freeze both prompts (A and B) and the success criterion
  |          |
  v          v
Holdout --> compare A and B on the same tickets
```

**Paired comparison.** Run both versions on the same records with identical model and settings. Decide how to count unparseable answers beforehand. Here they count as errors. The following numbers illustrate 100 independent records. Each record contributes to exactly one row. To find the total for a version, add the rows where it was right.

| Outcome on the same record | Records | Change in correct answers |
| --- | ---: | ---: |
| Both right | 70 | 0 |
| Both wrong | 10 | 0 |
| New version fixed an answer | 15 | +15 |
| New version introduced an error | 5 | −5 |

The old version got 75 right and the new one got 85 right. Accuracy rose from 75% to 85%, a gain of **10 percentage points**. For moderation, examine the five new errors separately. An increase in false approvals can violate an [acceptance criterion](#task-acceptance) even when average accuracy improves.

**First steps · 2/5** · [Trace the missing passage →](#rag-evidence)

### Evaluating the evaluation {#eval-verifier-quality}

A high score is meaningful only if the tests distinguish the promised behavior from something that merely resembles it. Sample accepted and rejected solutions, write down what the task promised, and check each solution against the promise independently of the score. Look for two failure modes. A correct implementation may have been rejected because of an unstated constraint on its internals. A broken one may have passed because all tests missed the same input combination. [One order number in two stores](#agent-independent-verification)

This applies to public benchmarks as well. In an audit of the public portion of SWE-bench Pro (731 tasks), the authors estimated that about 30% of tasks were problematic, citing issues such as overly strict tests and requirements difficult to infer from the task statement. That estimate applies to the dataset studied. For your own suite, examine specific cases and record the specification, test, and environment versions. If only the verifier changes, rescore the saved solutions and report which scores moved and why. [SWE-bench Pro audit](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)

!!! analogy "Everyday analogy"
    If a scale gives an unexpected weight for a parcel, check the scale as well as the parcel. Try known weights, including two together: the scale might work for a light load and fail for a heavier one. In an evaluation suite, implementations with known behavior play the part of those weights.

Reference answers and an analysis of discrepancies are enough for this comparison. If a release decision depends on the size of the gain, [estimate uncertainty](#eval-statistics). For open-ended answers, give the judge [explicit scoring criteria](#53-eval-rubrics).

### Types of evaluation {#53-eval-types}

| Type | Method | When to use it | Everyday example |
| --- | --- | --- | --- |
| **Exact match** | Require equality with the reference | Classification, fact extraction | A multiple-choice test whose correct answer is B |
| **NLP metrics** (BLEU, ROUGE, token F1) | Compare words or token sequences with a reference | Summarization, translation, extraction | “Returns are allowed” and “Returns are not allowed” share several words despite opposite meanings |
| **Code execution** | Run generated code against tests | Code generation | A program must pass its unit tests |
| **LLM-as-a-judge** | Another model evaluates the answer | Open questions, writing quality | An editor reviews a reporter’s story |
| **Human evaluation** | People assess answers | Final validation and disputed cases | A focus group tests a product |

### LLM-as-a-Judge {#53-llm-as-judge}

To evaluate a model’s answer, you can give Chat GPT or Claude the original question, the answer, and the assessment criteria. Ask the judge to apply those criteria and explain its rating. You can also use this approach to compare answers from the same model under different prompts.

**Pitfalls**

- **Length bias.** Model judges may prefer longer, more detailed answers even when a shorter answer is better.
- **Position bias.** A judge may favor the first or second answer regardless of quality. Across a set of pairs, randomize whose answer appears first. If release depends on a particular comparison, present that pair in both orders. Have a person review it if the winner changes.
- **Self-preference.** A judge may favor answers generated by a model from its own family.

### Building an evaluation pipeline {#53-eval-practice}

1. **Collect labeled examples** with expected answers. Include common and borderline cases, empty input, and critical failure types. Choose the sample size according to the precision you need and the frequency of rare cases.
2. **Define metrics.** What matters for this task: accuracy, recall, style, or speed?
3. **Automate the run.** Write a script that processes the examples and calculates the metrics. Keep the results.
4. **Save the baseline results.** After changing the prompt or model, rerun the same cases and compare the answers in pairs.
5. **Keep confirmed failures** in a regression set. After tuning a fix on a known case, check generalization on separate held-out examples.

## 54. Lost in the Middle {#54-lost-in-middle}

In *Lost in the Middle*, the researchers shifted the position of a relevant document in question answering and of a key–value pair in retrieval. For several models, accuracy fell when the needed information appeared in the middle of a long input. The effect varied by task and model. These measurements describe answer accuracy. They do not establish a causal mechanism at the level of individual attention heads. [Liu et al., Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

**Testing your own RAG pipeline.** Take a question with a known answer and a set of documents where only one contains it. Move that document to the beginning, middle, and end, keeping the question in the same place. Repeat for several questions and context lengths. Check that each variant fits in the window, then compare accuracy by position. Where to put a classifier instruction needs a [separate experiment](#2).

---

## 55. Prompt chaining and task decomposition {#55-prompt-chaining}

Prompt chaining breaks a complex task into **a sequence of simpler steps**, each handled by a separate model call. The output of one becomes input to the next.

!!! analogy "Everyday analogy"
    One person measures a window for curtains, another cuts the fabric, and a third hems it. If the first person swaps height and width, the rest can do their jobs perfectly and still produce curtains that don’t fit. Checking the measurements before cutting saves work, but takes time of its own.

What separate steps give you

- **An intermediate result to check.** For example, compare extracted numbers with the source before writing a summary.
- **Check each step separately.** If step 3 produces the wrong result, check its input against the expected value. If the error came from upstream, work back to the first discrepancy. Fix it and rerun the entire chain.
- **A choice of models.** Use a less expensive model for simple stages and a stronger one for difficult stages.
- **Validation between steps.** Check format, quality, or safety before sending the result onward.

### Common patterns {#55-patterns}

| Pattern | How it works | Example |
| --- | --- | --- |
| **Sequential chain** | Steps run in order | Extract data → classify → compose an answer |
| **Conditional chain** | A result determines the next step | Detect language → translate if Russian → classify |
| **Parallel chain** | Run independent steps concurrently, then combine results | Sentiment analysis + entity extraction → final report |
| **Iterative chain** | Repeat a step with feedback | Generate → check → regenerate if needed |

### Map-reduce for long documents {#55-map-reduce}

If a document exceeds the [context window](#11-context-window){.term-link}, one option is map-reduce:

1. **Split:** divide the document into chunks that fit.
2. **Map:** process each chunk in a separate call, potentially in parallel.
3. **Reduce:** aggregate the intermediate results with a final prompt.

```text
chapters → summarize each chapter with clause references → do the summaries fit together?
                                                ├─ yes → produce the final answer and check the original
                                                └─ no  → summarize groups and repeat
```

!!! analogy "Everyday analogy"
    To count mentions of “budget” in a 500-page report, give each reader a different set of pages and have them count the mentions on those pages (map). Then add the counts (reduce). The readers can work in parallel. If you also need to explain an overrun, the final step has to connect explanations from different chapters.

Even chapter summaries may not fit into a single request for a large book. Combine them in levels, reserving room for each result. If a contract states a rule at the beginning and an exception in an appendix, independent summaries can lose that relationship. Retain source references, test questions that span chunks, and budget for both time and calls.

---

## 56. Token economics {#56-token-economics}

Application costs depend on rates, input and response length, cache hits, and repeat calls. A useful comparison is cost per successfully completed task.

### Ways to manage cost {#56-cost-optimization}

Calculate input and output charges separately using the chosen model’s rates. If cached input or reasoning tokens are accounted for separately, use the API’s usage breakdown.

| What to change | What affects the cost | What else to check |
| --- | --- | --- |
| Cache the shared prefix | Part of the input may use a different rate | Cache hit rate |
| Model or processing mode | Price per unit of work | Accuracy and retries |
| Asynchronous batch | The service may charge a different rate | Time to completion |
| Prompt and answer length | Number of billable tokens | Whether required information survives |
| Response format | Keys and syntax add tokens, but short fields may replace lengthy prose | Token count for the same content |
| Generation limit | Caps usage for one call | Truncations and the cost of retries |

**Before you start.** Use `llama-tokenize` from llama.cpp and the [Q6_K model file](#prompt-order-reproduction). In the model directory run `llama-tokenize -m Qwen3.5-4B-Q6_K.gguf --no-bos --ids -p 'Approved'`. In a `sh` shell, repeat the command with `'{"status":"Approved"}'` as the last argument. Compare the lengths of the ID lists. No server is needed.

**Counting example.** For a single status, the Qwen3.5-4B tokenizer from `Qwen3.5-4B-Q6_K.gguf` counts one token for `Approved` and five for `{"status":"Approved"}`. These counts exclude the chat template. Here the key and syntax add four tokens. A compact set of fields could use fewer tokens than a multi-line explanation.

**Estimating the cost of a request**

```
Cost = (input_tokens × input_price) + (output_tokens × output_price)

Illustrative rates invented for this calculation (per million tokens):
  Input:  $2.50 / 1M tokens
  Output: $10.00 / 1M tokens

  A prompt of 2,000 tokens and a response of 500 tokens:
  = (2000 × $0.0000025) + (500 × $0.000010) = $0.005 + $0.005 = $0.01

  10,000 such requests per day = $100 per day = $3,000 over 30 days
```

Compare cost per solved case when [switching models](#57-model-selection), [splitting a request into steps](#55-prompt-chaining) or [caching the prefix](#37-prompt-caching). Measure accuracy again for each variant.

---

## 57. Choosing a model for the task {#57-model-selection}

Using the most capable model for every request can add cost and latency without improving task quality. Choose the model by measuring the trade-offs that matter to your application.

### A decision framework {#57-decision-framework}

| What to compare | How to compare candidate models |
| --- | --- |
| Quality | Use the same requests, reference answers, and acceptance criteria. Inspect errors by task category. |
| Cost | For an API, count cost per completed task, including retries. For local inference, account for hardware, utilization, and maintenance. |
| Latency | Measure time to first token and complete answer at target lengths and load. |
| Privacy and availability | Trace data through services and logs. Check API quotas or the availability of local compute. |
| Adaptation | Check the tools supported by the exact version: instructions, adapters, fine-tuning, and tool calls. |

**Trying a cascade**

1. Start with a fast, inexpensive model.
2. Measure task quality with [evals](#53-evals){.term-link}.
3. If quality falls short, try a more capable model.
4. Production systems often use **routing**: send simpler requests to a small model and harder requests to a larger one.

---

## 58. Prompt versioning and lifecycle {#58-prompt-versioning}

Treat a production prompt like code. It evolves, and a change can introduce regressions. Versions let you roll back, identify the edit that caused a problem, run A/B comparisons, and coordinate work across a team.

### Prompt registries and CI/CD {#58-prompt-registry}

A **prompt registry** stores prompts centrally along with metadata:

- **Version:** v1.0, v1.1, v2.0, and so on.
- **Author and date:** who changed it and when.
- **Change log:** what changed and why.
- **Eval results:** quality metrics for each version.
- **Model:** the model the prompt was designed for.

**Using evals in a release.** Run a paired comparison on the [release regression set](#eval-paired-holdout) for each candidate prompt. Define the allowed accuracy change and maximum critical-error rate beforehand. For example, a confirmed disclosure of another store’s order blocks release even if average accuracy improves. Account for uncertainty and sample size: seeing no errors in ten requests says little about a rare failure. Save the versions, new error examples, and reason for the decision. After CI, continue to [checks on real traffic](#production-rollout).

!!! analogy "Everyday analogy"
    Before fitting a part, a factory worker checks its diameter with a gauge. An oversized part gets set aside. A crack inside the metal can still slip through. Prompt evaluations before a rollout catch the kinds of failures their checks cover.

A model name can be a moving alias or a specific snapshot. Record the actual revision returned when available. Before switching, compare old and new configurations on the same examples for errors, latency, and cost.

**Tools.** Examples include PromptLayer, LangSmith, Braintrust, or Git plus your own evaluation scripts.

---

## 59. Error handling and fallback strategies {#59-error-handling}

A customer sees “Could not retrieve order status.” To decide what to do next, the application must know where the request failed and whether the service already carried out the operation.

### When to retry and what to tell the user {#59-retry-patterns}

| What happened | What the application does |
| --- | --- |
| The service temporarily rate-limited requests | Honor `Retry-After` when supplied. Increase the delay between attempts and add jitter so clients don’t all return at once. Limit both the number of attempts and total wait. |
| Paid quota exhausted, invalid key, or access denied | End the request with a clear message. Retrying under the same conditions won’t fix the cause. For some APIs, inspect the body of a 429 response to distinguish causes. |
| Timeout after sending a command | A read can be retried within budget. Before repeating a write, check the operation result by ID or use the service’s idempotency key. [Ticket example](#tool-idempotency) |
| Truncated or schema-invalid answer | Inspect the stop reason and validate the object. A bounded regeneration attempt may fix a formatting error. |
| Plausible answer, questionable order status | Verify the store, number, and status against the system of record. A regex checks number format. Agreement between models cannot establish that the order exists. Report if the source is unavailable. |
| Model refusal | Return the product’s specified response. If the task is genuinely ambiguous, ask for clarification. A justified refusal ends this branch. |
| Primary service unavailable | Use a tested fallback only if it is approved for the data and operations and supports the required contract. Otherwise report temporary unavailability. |

---

### Observability after release {#observability-trace}

A model gave the wrong holding period for a pickup order. A **trace** connects the stages of one request through a common `trace_id`. Each stage (span) has its own `span_id`. Its `parent_span_id` identifies the stage that called it. The example uses abbreviated, fictional IDs.

| trace_id | span_id | parent_span_id | ms |
| --- | --- | --- | ---: |
| ex-42 | s1 | — | 360 |
| ex-42 | s2 | s1 | 35 |
| ex-42 | s3 | s1 | 310 |
| ex-42 | s4 | s1 | 8 |

Span `s1` covers the entire request. All three child spans point to it. The longest is `s3`. Its 310 ms are already included in the parent’s 360 ms. To find the cause of the wrong answer, inspect the details of each stage.

- **s2. Retrieve policies.** The `lookup_policy` tool found `P1@v3` and `P2@v4` in index `i7`. Only `P1@v3` made it into the prompt.
- **s3. Generation.** Prompt `pickup-v3`, model revision `m2`, 260 input and 18 output tokens. First token after 140 ms, normal completion.
- **s4. Validate answer.** Schema passed. Source `P1@v3` gives courier delivery times, but the request concerns pickup. Sent for review.

The model completed within the limit. The relevant passage `P2@v4` was found but disappeared while assembling context. Use the trace to reproduce document selection on anonymized data and [check the answer against the source](#rag-evidence). An HTTP 200 alone could not show this. In production, also record attempt IDs for retries. Keep only necessary attributes and define who can read traces and how long they are kept. [Traces, metrics, and logs in OpenTelemetry](https://opentelemetry.io/docs/concepts/observability-primer/)

**Across many requests.** A higher 95th-percentile time to first token (p95 TTFT) means latency increased at the boundary of the slowest 5% of requests. A rising fraction of answers stopped by the token limit signals a completion problem. A falling fraction supported by the source on a labeled sample signals a quality problem. These measures have different denominators and causes. Compare them before and after release by model, prompt, and index version.

!!! analogy "Everyday analogy"
    **A parcel tracking number.** For one parcel, you can see which depot accepted it, where it went, and where an address was mixed up. That is a trace. Across parcels, you can count late deliveries and wrong recipients. A faster truck won’t fix a parcel delivered on time to the wrong address.

If you collect these traces with OpenTelemetry, [compare model and tool fields with the GenAI conventions](#otel-reference).

### Rolling out a change and knowing when to roll back {#production-rollout}

Suppose a new version answers order-status questions. In a **shadow deployment**, it receives copies of authorized requests, while customers still see the current version’s answer. The shadow reads data with notifications and writes disabled. Compare both answers with the record for the same store and number as it stood at request time.

In a **canary deployment**, the new version serves a small, preselected share of real requests. Agree on stop criteria and minimum observations first. Confirmed disclosure of another store’s status, for example, halts rollout immediately. For cost and latency, wait for enough comparable requests. Track p95 and p99 for first token and full response, the fraction of verified statuses, and cost per successful request. Account for changes in the proportion of long requests.

If a stop criterion triggers, route traffic back to a known compatible combination of prompt, model, and index. Repeat control requests to confirm that both correct answers and service performance have recovered.

If the agent requested a support ticket during the canary, check that operation separately. Look up its operation key in the log and match it against the support system. If the response was lost, keep the operation pending reconciliation until its outcome is confirmed. Close an existing ticket only if the service rules allow it and you have the required permissions. [Recovering an operation by its key](#agent-recovery)

---

## 60. MCP (Model Context Protocol) {#60-mcp}

MCP (Model Context Protocol) defines how an application exchanges messages with servers. A client can read a **resource** such as a document, supply arguments to a **prompt template**, or call a **tool** such as calendar search.

### MCP architecture {#60-mcp-architecture}

- **Host:** an application such as an IDE or chat client. It creates clients, manages permissions, and determines which tools and data are available to the model.
- **Client:** the host component that exchanges messages with one server. Each request carries the protocol version and supported client capabilities.
- **Server:** provides advertised capabilities such as tools or resources. A server may serve clients from several hosts.

```text
User → Host (IDE or chat) ↔ model
                 ├── Client A ↔ Server A (documents)
                 └── Client B ↔ Server B (calendar)
```

For example, the model proposes a calendar search. The host checks permission and sends the request to the calendar server through Client B. The server replies, and the host decides how much of the result to pass to the model. In the July 28, 2026 MCP specification, requests are self-contained. A server can advertise its capabilities in response to `server/discover`. [Architecture in the current MCP specification](https://modelcontextprotocol.io/specification/latest/architecture)

**Why this matters for prompt engineering**

- **Standard operations.** A client can discover and invoke tools through common operations. Each server still needs a handler that turns a tool request into an operation on its service.
- **Ecosystem.** Existing MCP servers connect to databases, GitHub, Slack, Google Drive, and file systems, among other services.
- **Tool descriptions.** The host selects available tools and converts descriptions from the MCP server to the model’s tool-calling format. The [system prompt](#31-system-prompt) guides when the model proposes a call. The application checks permission to execute it.

The integration owner decides whose authority a call uses, how permissions are checked, and what happens on failure. Test load and recovery against the selected service. [Permissions for an order lookup](#agent-tool-identity)

---
