# How a model generates text {#ii}

## 13. Inference {#13-inference}

**Inference** means using a trained model. In ordinary generation the network runs a forward pass with fixed weights to produce logits for the next token. The decoder selects a token. If generation continues, the system appends that token to the sequence for the next step.

**Two measures of inference performance**

- **[Latency](#15-latency-ttft-time-to-first-token){.term-link}** measures how long the answer takes.
- **[Throughput](#16-throughput-tokenssec){.term-link}** measures how many tokens are generated per second.

---

## 14. Prefill / Decode Phases {#14-prefill-decode-phases}

[Inference](#13-inference){.term-link} has two phases:

**Prefill.** The server processes the available prompt and, for a model with a KV cache, stores keys and values. With a causal mask, it can compute several positions in parallel. Long inputs can be processed in chunks.

**Decode.** After the first token is chosen, the model processes it with the saved KV cache and returns scores for the next one. This repeats one token at a time.

!!! analogy "Everyday analogy"
    During an exam, first you read the question and work out what it asks. Then you write the answer. These correspond roughly to prefill and decode.

The diagram measures [TTFT](#15-latency-ttft-time-to-first-token) from sending a request to receiving the first token. It includes queueing, data transfer and prompt processing.

```text
request → queue → prefill → first token → decode → token → … → last token
|                 input K/V                K/V extended at later steps
|←             TTFT                    →|
|←                        time to complete response                     →|
```

---

## 15. Latency / TTFT (Time to First Token) {#15-latency-ttft-time-to-first-token}

- **Latency** here is the elapsed time between the request and the complete response.
- **TTFT** is the time until the first token arrives.

**In practice.** Measure TTFT for short and long requests, with warm and cold caches. A growing queue can make even a short prompt feel slow.

---

## 16. Throughput (tokens/sec) {#16-throughput-tokenssec}

Distinguish the rate seen by one client from total server throughput. If each of four clients receives 25 tokens in one second, the server produced 100 output tokens per second. Report concurrency and count input and output tokens separately when comparing measurements.

!!! analogy "Everyday analogy"
    A store has four registers. Each serves one customer per minute. The store serves four customers per minute even though an individual transaction still takes a minute.

**Connection to [quantization](#24-quantization-gguf-gptq-awq-exl2).** Quantization reduces weight storage. Its speed effect depends on hardware, format, and the compute kernels available.

---

## 17. Batch Size / Continuous Batching {#17-batch-size-continuous-batching}

**Batch size** here counts requests that the server processes together at a given step.

With **continuous batching**, a server can admit a new request while others are still running. Suppose there are two slots. Request A finishes after step 2, B takes five steps and C is waiting. A dot marks an idle slot.

```{.text .ascii-diagram role="img" aria-label="With fixed batches C waits until step 6, after both A and B have finished. With continuous batching C takes A’s slot at step 3 while B is still running."}
Step          1 2 3 4 5 6 7 8

Fixed batches
Slot 1        A A . . . C C C
Slot 2        B B B B B . . .

Continuous batching
Slot 1        A A C C C . . .
Slot 2        B B B B B . . .
```

An **asynchronous Batch API** lets you submit, for example, 10,000 records for classification and retrieve the answers later. The server determines how to schedule the work.

---

## 18. Speculative Decoding {#18-speculative-decoding}

A small **draft model** quickly proposes several candidate tokens. A larger target model verifies the proposed tokens together in one pass.

!!! analogy "Everyday analogy"
    An assistant drafts a letter. You can scan and approve whole passages at once instead of dictating every word. When the draft goes wrong, you correct it at that point.

With an exact acceptance and correction algorithm, the target model’s distribution is preserved. The speedup depends on draft cost and acceptance rate. If the target rejects proposals frequently, there may be no gain. [Leviathan et al., Speculative Decoding](https://arxiv.org/abs/2211.17192)

---

## 19. Beam Search {#19-beam-search}

Greedy decoding keeps one continuation. At each step, beam search keeps **several partial sequences** with the best cumulative scores. These candidates are called beams. It picks the best answer among the survivors. [Other token selection methods](#sampling){.term-link}

!!! analogy "Everyday analogy"
    In chess, playing a single move resembles committing to one continuation. Mentally exploring three to five lines several moves ahead is closer to beam search: you keep a shortlist of promising sequences.

Keeping and comparing several prefixes takes extra memory and computation. Test whether the results suit translation or open-ended conversation on examples of the actual task.

---

## 20. Token Probability / Log-Probability {#20-token-probability-log-probability}

At each step the model produces [logits](#logits). Comparing scores suffices to find the highest-scoring allowed token. For random sampling the decoder obtains a distribution over the remaining candidates.

**Token probability** is the conditional probability of a particular token given the prefix. Check which distribution the number refers to. In the [rule-order experiment](#_13), for example, scores were recorded before filtering.

A **logprob** is the logarithm of a token’s conditional probability given its context. With natural logs, `p = 10⁻⁶` gives `ln(p) ≈ −13.82`, and `10⁻⁷` gives about `−16.12`. Using base 10 would give −6 and −7. Check the base before comparing values. Multiplying probabilities over successive steps corresponds to adding their logarithms.

For a fixed pair of tokens A and B, the probability of starting the response with that pair is `P(A | input) × P(B | input, A)`. To require the model to emit EOS immediately after B, multiply by `P(EOS | input, A, B)` as well. A server stopping at a length limit is a different event.

!!! analogy "Everyday analogy"
    Two maps can give the same distances in miles and kilometers. The numbers differ, but their ordering stays the same. Likewise, within one log scale, the more probable token has the larger logprob.

A high probability for the word “delivered” tells you about a text continuation. The delivery service’s record tells you whether a particular order was delivered.

---
