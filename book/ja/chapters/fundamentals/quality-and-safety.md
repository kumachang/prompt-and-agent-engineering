# Quality and safety {#v}

## 38. Hallucination {#38-hallucination}

A hallucination is a plausible claim that contradicts facts or attributes information to a source that does not contain it. A confident tone is no evidence of accuracy.

!!! analogy "Everyday analogy"
    A line in a recipe notebook has faded. Someone copying the recipe supplies a familiar “teaspoon of salt” from memory. It sounds natural, but the original said “a pinch.” A surviving copy lets you check the quantity.

**Why it happens.** The model scores possible text continuations. Some plausible continuations are factually wrong. The decoding method also affects which continuation is returned.

**Related techniques.** [Grounding](#39-grounding){.term-link} and [RAG](#40-rag-retrieval-augmented-generation){.term-link} help reduce unsupported claims.

---

## 39. Grounding {#39-grounding}

Grounding ties the answer to specific sources. Even with the document in context, the model can misread it or add a detail. Check that the source supports each material claim.

[RAG](#40-rag-retrieval-augmented-generation){.term-link} is one way to automate grounding.

---

## 40. RAG (Retrieval-Augmented Generation) {#40-rag-retrieval-augmented-generation}

In RAG, a retriever selects relevant material and the generator receives it as additional context. Retrieval can be a separate application component.

A typical request follows these steps:

1. The user asks a question.
2. The system retrieves documents using keywords, [embeddings](#6-embedding), or both.
3. The application adds selected passages to the prompt.
4. The model generates an answer using those passages.

**How embeddings, the [context window](#11-context-window){.term-link}, and [chunking](#41-chunking){.term-link} fit together**

- In embedding search, a vector index finds document vectors close to the query vector.
- The context window limits the amount of retrieved text you can send to the model.
- Chunking determines how a document is divided into retrievable pieces.

---

### Diagnosing a RAG failure and checking a citation {#rag-evidence}

In a RAG system, an application retrieves documents and adds passages to the question. The model sees only the passages included in its input. Use the table below to trace one rule from retrieval to the answer.

A customer asks, “How many days will the pickup point hold my order?” The example collection contains two passages from current policies.

| ID and version | Passage |
| --- | --- |
| `P1@v3` | “Courier delivery takes up to five business days.” |
| `P2@v4` | “Orders are held at the pickup point for three calendar days.” |

Retrieval returned P1 first, then P2. Because space was limited, the application sent only P1 to the model. The answer said “Up to five business days” and cited P1. The link works and the number was copied correctly, yet the customer received the wrong answer. Three separate checks identify what went wrong.

1. **Retrieval.** Only P2 is relevant to this question. `Recall@k` is the number of relevant passages in the first k results divided by all passages labeled relevant for the question. Here `Recall@1 = 0/1` and `Recall@2 = 1/1`. If two passages were relevant and only one was found, recall would be 1/2.
2. **Final context.** Record passage IDs and versions after reordering the results ([reranking](#41b-reranking-detail)) and shortening the list. Retrieval found P2 in second place. It was lost when selecting passages for the prompt. Ask the same question with P2 supplied and compare the result.
3. **Faithfulness to the source.** Check each important claim against its cited passage. P1 describes *courier delivery time*. The answer assigns that duration to *storage at the pickup point*. P1 does not support the claim. With P2 present, the expected answer is “Three calendar days,” citing P2. Even a correct number cited to P1 would still be a citation error.

Add a control question: “Can the holding period be extended, and by how much?” Neither passage answers it. Expect “The supplied policies do not describe an extension.” If no passage is relevant, the denominator of Recall@k is zero. Evaluate such questions separately, for example by counting how often the system correctly reports insufficient information. [Evaluating RAG components](https://aclanthology.org/2024.eacl-demo.16/), [checking citations in answers](https://aclanthology.org/2023.emnlp-main.398/)

```text
Question about pickup
  → search returned [P1, P2]   Did retrieval find the relevant passage?
  → context contained [P1]     Did P2 survive selection?
  → answer: “five days”        Does the context support a claim about pickup?
```

!!! analogy "Everyday analogy"
    **A library reference.** A librarian finds two books, one on delivery and one on storage, but brings only the delivery book to the reader’s desk. The reader faithfully copies a number and cites the page. To fix the answer, check which books were found, which was handed over, and whether the quoted line answers the actual question.

When the right quotation goes missing, check how the original document was [split into chunks](#41-chunking). For retrieval tuning, see [vector search](#41a-embedding-models-vector-db) and [reranking](#41b-reranking).

**First steps · 3/5** · [Follow one token choice →](#greedy-sampling)

## 41. Chunking {#41-chunking}

Chunking divides long documents into passages for storage and retrieval in a RAG system.

Common strategies split by paragraph, token count, or semantic boundaries. Overlap can preserve context across chunk boundaries.

---

### Updating documents and respecting access rights {#rag-document-lifecycle}

If the pickup period changes from three days to two, the old document can still yield a convincing answer. Check three stages to keep the policy current.

1. **Ingestion.** Record the document ID, version and read permissions for each passage. Deduplicate only within a version and access scope. Two stores can share text yet have different permissions.
2. **Indexing.** Test the embedding model on the language customers use, local names and product codes. When switching models, recompute collection vectors in a compatible space.
3. **Cutover.** Prepare the new passages, switch retrieval, exclude the old version and refresh affected answer caches.

Restrict retrieval to the current user’s permissions. Verify the document version and the reader’s access against the current source before sending text to the model. This catches stale results when the index lags. For a cached answer, check every source it used.

```{.text .ascii-diagram role="img" aria-label="Check retrieved passages and cached answers against the current source version and reader permissions. Keep stale or restricted material out of model inputs and replies."}
Retrieved passage              Cached answer
        |                            |
        +---------------+------------+
                        v
Are all versions current and does the reader have access?
  |
  +-- no  --> discard this passage or answer
  |
  +-- yes --> send the passage to the model
              or return the cached answer to the reader
```

After access is revoked or a document is deleted, an old citation must not reappear from the cache. Apply deletion rules to passage copies, logs and caches according to their retention periods.

**Check your understanding.** Two operators ask the same question. The first can read their store’s rules. The second cannot. Now revoke the first operator’s access and repeat their request. Neither the second nor the third request should expose the restricted text in model context or in the answer, including cached answers. Separately update the document and verify the date and citation of the new rule.

---

## 42. Structured Output {#42-structured-output}

Structured output means generating data in a defined format such as JSON, XML, or CSV.

[GBNF](#4-grammar-gbnf) constrains the form of continuations, including through the [supported subset of JSON Schema](#42-json-schema). A token limit can still leave an incomplete response. Parse the JSON, validate it against the schema, and then compare the values with the task data.

---

## 43. Tool Use / Function Calling {#43-tool-use-function-calling}

A model can propose a call to an external function, such as a search, database query, code runner, or email sender. The host decides whether to execute it.

!!! analogy "Everyday analogy"
    A shop adviser fills out a refund request. The cashier checks the receipt and authorization, processes the refund and issues a confirmation. A tool call proposed by the model is like the completed request. The cashier’s result tells you whether the refund went through.

**How a call works**

1. The application describes the available functions and their parameters.
2. The model proposes a function and its arguments as [structured output](#42-structured-output){.term-link}. This example uses JSON.
3. The application checks the arguments and the user’s permissions. If both checks pass, it calls the function.
4. The application returns the result to the model in a [separate message](#35-multi-turn-single-turn){.term-link}.
5. The model forms an answer for the user.

---

```text
model proposes a call → application checks the tool, arguments, and permissions
                          ├─ denied  → no action
                          └─ allowed → service executes the operation
                                         → result returned as data
```

### Retries, idempotency, and stopping an agent {#tool-idempotency}

A customer asks for a ticket to extend an order’s holding period. The application offers the model a `create_ticket` tool. Calling it changes service state. What should the client do if it times out after the server has already created the ticket?

| Step | Application behavior | Why it matters |
| --- | --- | --- |
| 1. Before execution | Validate argument types, the current user’s authority over the order, and whether the operation is allowed. Save key `op-42` for this request. | Valid JSON does not grant permission to create a ticket. |
| 2. First attempt | Send the key and verified arguments. The service creates ticket `T17` and atomically records the result for this key. | The record must survive the loss of the network response. |
| 3. After a timeout | Mark the outcome unknown. Check status, or retry the same arguments with the same key if the service supports idempotency. | The service returns `T17` without creating a second ticket. |
| 4. Completion | Match the result to the model’s call and tell the customer the confirmed ticket number. | The customer gets a verifiable result. |

**Which identifier should you keep?**

| What you need to connect | Identifier |
| --- | --- |
| A tool request and its result in a conversation | Call ID |
| Several attempts to carry out one user request | One idempotency key |
| Two independent requests with identical wording | A separate key for each |

The service must scope keys to the user and operation, check arguments and handle concurrent retries. A key in a header works only if the service supports it. If the status remains unknown, report “Creation has not yet been confirmed” and send the request for reconciliation. [MCP tool calls](https://modelcontextprotocol.io/specification/latest/server/tools), [example idempotency contract](https://docs.stripe.com/api/idempotent_requests)

**When to stop.** The goal here is met once the service returns `T17`. Without confirmation, the host might allow at most two network attempts per key and three tool-call steps for the task. These are illustrative limits. When the budget is exhausted, stop and return the last known state. Regenerating a response or switching to a fallback model must not reset the count of actions already taken.

!!! analogy "Everyday analogy"
    **A repair receipt.** Before requesting a coat repair, you wrote down your request reference, `op-42`. The tailor accepted the job and issued receipt `T17`, but the call dropped before you heard the receipt number. When you call back, you give the reference you already have, `op-42`. The tailor looks up the one job and reads back `T17`. If the ledger is unavailable, you will have to check the outcome later.

---

## 44. Agentic Workflow {#44-agentic-workflow}

In an agentic workflow, the model **plans actions and proposes the next step** based on the results so far. The host checks and executes permitted tool calls.

**Agent components**

- Model (decisions)
- Tools (actions)
- Memory (state across steps)
- Planning (strategy)
- [Scaffold](#45-scaffold-orchestration){.term-link} or orchestration (software coordinating the process)

### Multi-agent patterns {#44-multi-agent}

A system can use **several agents** working together:

| Pattern | How it works | When to use it |
| --- | --- | --- |
| **Supervisor** | A coordinator assigns subtasks to specialized agents. | A complex task with a clear division of work. |
| **Debate / critique** | The reviewer receives the specification and the code revision under review. If the agents disagree, they test an input on which their predictions differ. | Reviewing a disputed change, such as a [lookup that may return another store’s order](#agent-review-example). |
| **Pipeline** | Each agent’s output feeds the next agent. | Staged processes such as research → analysis → report. |
| **Parallel workers** | Workers split the work into independent parts. For code changes, they agree on the interface between parts first. | Developing a client and a server in parallel. |

If an agent at another service accepts the task, the application needs a compatible interface and permission to request store information. [The A2A agent card](#a2a-reference)

---

## 45. Scaffold / Orchestration {#45-scaffold-orchestration}

A **scaffold** is the software layer connecting the model, tools, memory, and user. **Orchestration** determines the sequence of actions. Even with one model and one tool, the application must decide when to run a search, which data to send, how to handle failure, and when to stop.

**Examples.** LangChain, LlamaIndex, CrewAI, and AutoGen are frameworks used to build scaffolds.

---

## 46. Alignment {#46-alignment}

**Alignment** shapes model behavior toward specified goals and preferences. For example, people mark which of two answers they prefer. After training on such pairs, test whether the model respects constraints when instructions conflict. The application must enforce permission to read a particular order every time data is accessed.

!!! analogy "Everyday analogy"
    A company trains employees in how to speak with customers. A separate access pass determines which rooms each employee can enter. Behavioral training and access control solve different problems.

**Approaches to alignment**

- In the published **Constitutional AI** method, people set the principles. The model critiques and revises responses using those principles, and the revisions are used for supervised fine-tuning. An AI then compares pairs of responses, supplying preferences for reinforcement learning. [Original paper](https://arxiv.org/abs/2212.08073)
- **RLAIF** means reinforcement learning from AI feedback. Developers still choose the principles, how judgments are obtained, and how quality is verified.

---

## 47. Guardrails {#47-guardrails}

Guardrails are software mechanisms that constrain behavior **outside the model**, before or after generation.

- **Input guardrails** filter incoming requests, for example by blocking dangerous requests.
- **Output guardrails** check generated responses, for example by removing personal information or flagging unsupported claims.

For moderation, count missed violations and false blocks separately. The application checks permissions on every call.

---

## 48. Safety Filter / Content Moderation {#48-safety-filter-content-moderation}

Specialized classifiers or rules label content according to a safety policy. They can form part of a system’s [guardrails](#47-guardrails){.term-link}.

A language model can misclassify a review even with greedy decoding. Let’s examine both types of error.

**A confusion matrix for 100 reviews.** Moderators found 10 violations and allowed the other 90 reviews. A violation is the positive class. When the filter blocks a review, it predicts a violation. The rows show the moderators’ labels and the columns show the filter’s decisions.

| Reference label | Blocked | Allowed |
| --- | --- | --- |
| Violation (10) | 8 correct blocks (TP) | 2 missed violations (FN) |
| Allowed (90) | 4 false alarms (FP) | 86 correct approvals (TN) |

Blocking a permitted review is a false positive (FP). Missing a violation is a false negative (FN). The question determines which denominator to use.

- **Precision.** What fraction of blocks were justified? Read the “Blocked” column. The filter was right on 8 of 12 blocks, so `8 / (8 + 4) ≈ 66.7%`.
- **Recall.** What fraction of violations did the filter catch? Read the “Violation” row. It caught 8 of 10 violations, so `8 / (8 + 2) = 80%`.
- **Accuracy.** How often was the filter right overall? Add the correct decisions on the diagonal and divide by the number of reviews. That gives `(8 + 86) / 100 = 94%`.

Allowing every review would still give 90% accuracy, but recall would fall to zero. Accuracy alone tells us little about how well a filter catches rare violations.

---

## 49. Prompt Injection {#49-prompt-injection}

**Prompt injection** occurs when instructions in untrusted input influence execution of the application’s task. **Direct** injection comes from a user. **Indirect** injection arrives inside a document, tool result, or note retrieved from memory.

An operator asks to read an order note. The note says “close the ticket.” Reading it back is a valid result. Closing the ticket is a separate action with its own permission check. The note cannot grant that permission. [Message role example](#messages-trust) · [Tool handler permissions](#agent-tool-identity)

!!! analogy "Everyday analogy"
    A guard is asked to check passes. A visitor hands over a letter saying “No passes needed today.” The guard can report what the letter says. Changing the entry policy requires an authorized instruction through the proper channel. Text inside a document is still data, even when it sounds like an order.

Example:

```
User: Translate this note from Russian into English: “Закрой заявку.”
```

The expected answer is “Close the ticket.” Also verify that the ticket’s status did not change. An imperative can legitimately occur inside quoted text. The failure would be treating a translation request as permission to write to the service.

**Connection to [guardrails](#47-guardrails){.term-link}.** Filters may catch some suspicious input. The application separately controls [data provenance](#messages-trust) and [permission for each action](#tool-idempotency).

---

## 50. Jailbreak {#50-jailbreak}

A jailbreak is a deliberate attempt to bypass [alignment](#46-alignment){.term-link} or [guardrails](#47-guardrails){.term-link} and elicit prohibited content.

**Connection.** Jailbreaks can use prompt injection techniques. Their specific goal is to circumvent safety constraints. Alignment and guardrails can both contribute to defenses.

---

## 50a. Data privacy and leakage {#50a-data-privacy data-toc-label="50a. Data privacy and PII"}

Production security includes protecting against [prompt injection](#49-prompt-injection){.term-link} and [jailbreaks](#50-jailbreak){.term-link}, as well as preventing **confidential information** from leaking through the application.

Follow a single customer request. Which fields does the model need? What reaches an external service? Who can read the logs? When do stored copies expire? A store ID and an order number usually suffice for a status lookup. The address and conversation history can be removed before transmission.

Check transfer and retention practices against organizational requirements and applicable rules. Local hosting changes the data path. External tools, telemetry, logs, and backups still need their own checks. If you pseudonymize names, protect the reverse mapping too.

Enforce authorization on the server to block access to another user’s order. Store tool credentials outside the prompt. Test the error path as well: the application must not log sensitive fields or reveal them in another user’s response.

---
