# Part 1. How a language model works {#i}

## 1. Transformer {#1-transformer}

A language model can continue a text one [token](#2-token-subword) at a time. Imagine “Snow falls tonight” split into three tokens. Given the first two, the model scores possible continuations. Each token has a position in the sequence. During training the whole example is available. What keeps the position of “falls” from seeing “tonight”?

In an autoregressive Transformer a **causal mask** lets each position use itself and the positions to its left. Even when the server processes multiple positions in parallel, the second cannot use the third. Other architectures, such as Mamba, use state space models. [Transformer](https://arxiv.org/abs/1706.03762), [Mamba](https://arxiv.org/abs/2312.00752)

!!! analogy "Everyday analogy"
    Imagine reading a mystery novel. A reader with only a short running summary might lose track of an early clue. A reader who can flip back through the pages can connect a clue in chapter one to an event in chapter twenty. Attention gives a transformer access to earlier positions in its available context.

How does a single Transformer decoder block process a token? Each position starts with a vector, a list of numbers. The initial representation of a token is its [embedding](#6-embedding).

1. [Causal self-attention](#8-attention-self-attention) gathers information from the current and preceding positions.
2. The same feed-forward network (FFN) transforms the result separately at each position.

A **residual connection** adds a sublayer’s input to its output. Follow both paths to each `+`. In this block, normalization controls the scale of the numbers before each sublayer.

```{.text .ascii-diagram role="img" aria-label="Add the attention output to the original input. The FFN receives the normalized sum. Add its output to the sum before normalization."}
Input
  +----------------------+
  v                      |
Normalization            |
  v                      |
Causal self-attention    |
  v                      |
 (+) <-------------------+
  +----------------------+
  v                      |
Normalization            |
  v                      |
 FFN                     |
  v                      |
 (+) <-------------------+
  v
Block output
```

---

## 2. Token / Subword {#2-token-subword}

A model processes **tokens**, pieces of text that can represent a word, part of a word, punctuation, or a single character.

A tokenizer might split the Russian word “непредсказуемость” (unpredictability) into `не` + `пред` + `сказ` + `у` + `емость`, or the English word “unhappiness” into `un` + `h` + `appiness`. Actual splits depend on the tokenizer and can cut across grammatical word parts. Short, common words such as “the” or the Russian “и” may fit in a single token. With some tokenizers, that token can include the space before the word.

Each token in the vocabulary has a numeric ID. Each occurrence occupies one position in the [context window](#11-context-window). The token count often determines the [cost of a request](#56-token-economics).

---

## 3. Tokenizer / Tokenization {#3-tokenizer-tokenization}

A **tokenizer** converts text into a sequence of token IDs. Several models can share a tokenizer. Changing the vocabulary or the splitting rules can produce a different sequence for exactly the same text.

!!! analogy "Everyday analogy"
    Two print shops set the word “unhappy” using stamps. One has stamps for “un” and “happy”. The other has “unh” and “appy”. The printed word is identical, but the lists of stamps differ. A tokenizer likewise uses its own vocabulary and rules. A boundary can fall even inside a familiar word part.

To compare two tokenizations, give both tokenizers the same string, including spaces and punctuation. Look at where each piece starts and ends in the original text. Different vocabularies can assign different IDs even to identical pieces. To measure prompt length, count tokens with the tokenizer used by your chosen model.

---

## 4. BPE (Byte Pair Encoding) {#4-bpe-byte-pair-encoding}

Byte-pair encoding (BPE) is a widely used tokenization algorithm. During vocabulary training, it repeatedly merges frequent adjacent pairs of units. The initial units can be characters or bytes. When encoding a new string, the tokenizer applies the learned merge rules in priority order.

!!! analogy "Everyday analogy"
    A shorthand writer gives the frequent pair “t” and “h” one symbol. Later the writer combines that symbol with “e”. For a new text the writer uses the learned abbreviations in the established order.

**In practice.** A frequent sequence in a tokenizer’s training data may have its own token. To compare Russian prose with Python code, feed both actual strings to the same tokenizer and count the resulting IDs. [BPE for rare words](https://aclanthology.org/P16-1162/)

---

## 5. BOS / EOS / PAD tokens {#5-bos-eos-pad-tokens}

A tokenizer may reserve special tokens:

- **BOS** (beginning of sequence) marks where the input starts.
- **EOS** (end of sequence) marks the end of a sequence. A runtime may also stop at a separate end-of-turn marker.
- **PAD** (padding) fills unused positions so that sequences in a batch can have the same length.

The set of special tokens depends on the tokenizer and chat template. Generation can also end at the output-token limit or another stopping condition, even without EOS.

---

## 6. Embedding {#6-embedding}

An input **token embedding** is a learned vector looked up by token ID. Subsequent layers transform it using the surrounding context. For document retrieval, an [embedding model](#41a-embedding-models) produces a vector for a whole query or passage. How well vector proximity reflects the meaning you care about depends on training and the similarity metric.

For example, [cosine similarity](#41a-embedding-models) compares the directions of two nonzero vectors. A score close to 1 means they point in nearly the same direction. Two passages with such vectors can still differ on an important detail, such as an order number.

!!! analogy "Everyday analogy"
    Each product has a description. To compare two shopping baskets, you need a description of each basket as a whole. A catalog of individual items alone cannot tell you whether the baskets serve the same purpose.

---

## 7. Positional Encoding {#7-positional-encoding}

Token order changes meaning. The original Transformer adds positional vectors to the input embeddings. Other architectures encode position directly in the attention calculation.

**Further study.** The [next section](#8-attention-self-attention) introduces two vectors. A query Q describes what the current position looks for, and a key K is compared with that query. RoPE rotates these vectors according to position. Scaling settings for long texts depend on the model. [RoFormer](https://arxiv.org/abs/2104.09864)

---

## 8. Attention / Self-Attention {#8-attention-self-attention}

**Attention** assigns weights to the available positions. A larger weight gives that position’s data a larger contribution to the result. In self-attention the positions belong to the same sequence.

In “Anna went to the store. She bought milk,” the representation at “she” can draw on the earlier name “Anna.”

**How two vectors become one.** Consider one attention head at position 2. It can see position 1 and itself. The causal mask hides future positions. Each visible position has two vectors. The head uses the **key K** to decide how much weight to give that position. The **value V** supplies the data that goes into the result.

Compare the **query Q** at position 2 with each key. First divide the query by the square root of the number of coordinates in a key. Our keys have two coordinates, so the divisor is √2. Suppose `Q₂ / √2 = (ln 3, 0)`. We chose ln 3 to keep the arithmetic simple, since `exp(ln 3) = 3`.

Each score is a dot product. Multiply the corresponding coordinates of the scaled query and the key, then add the products.

| # | Key K | Value V | Score | Weight |
| --- | --- | --- | --- | --- |
| 1 | (1, 0) | (4, 0) | ln 3 × 1 + 0 × 0 = ln 3 | 3/4 |
| 2 | (0, 1) | (0, 8) | ln 3 × 0 + 0 × 1 = 0 | 1/4 |

Where does the last column come from? [Softmax](#softmax) takes the exponentials of the scores, here 3 and 1, and divides each by their sum, 4. In the diagram, `sqrt(2)` means √2 and `x` multiplies each V by its weight. Add the results coordinate by coordinate.

```{.text .ascii-diagram role="img" aria-label="The scaled query Q2 scores ln 3 and 0 against K1 and K2. After softmax, add three quarters of V1 and one quarter of V2 to get (3, 2)."}
                 Q2 / sqrt(2)
                  /        \
          compare to K1   compare to K2
                  |          |
                ln 3         0
                  |          |
                  v          v
               [    softmax     ]
                  |          |
                 3/4        1/4
                  |          |
V1 = (4, 0) ----> x          x <---- V2 = (0, 8)
                  |          |
                (3, 0)    (0, 2)
                  |          |
                  +--> (+) <-+
                        |
                        v
                      (3, 2)
```

`¾ × (4, 0) + ¼ × (0, 8) = (3, 0) + (0, 2) = (3, 2)`

Comparing Q with the keys K determined the weights. The coordinates came from V. At the [next step](#10-kv-cache), the same values will get different weights.

---

## 9. Multi-Head Attention {#9-multi-head-attention}

In standard multi-head attention, each head learns its own transformations (projections) from the input vector to Q, K and V. Heads compute attention in parallel and the layer combines their outputs. A head may develop a pattern, such as attending to the preceding word, without having been assigned a specific job like checking grammar.

!!! analogy "Everyday analogy"
    Photographs of a table from several angles reveal details that one view might hide. What you can distinguish depends on the angle.

**Connection to the [KV cache](#10-kv-cache).** In ordinary multi-head attention, each query head has its own K and V heads. Grouped-query attention (GQA) shares a K/V pair among several query heads. Multi-query attention (MQA) uses one such pair per layer. [Ainslie et al., GQA](https://arxiv.org/abs/2305.13245)

---

## 10. KV Cache {#10-kv-cache}

An attention layer stores the keys (K) and values (V) it has computed for earlier positions. At the next step, the new query can use those arrays alongside the current position’s data. This saves recomputing the earlier keys and values. The implementation determines the cache layout and numerical precision.

The initial processing of the input is called *prefill*. Once the first output token has been selected, each *decode* step processes the newly appended token to score the next one. [Both phases on a timeline](#14-prefill-decode-phases)

**Add a third token** to the [two-position example](#8-attention-self-attention). Read the first two K and V pairs from the cache. For the new position, compute `Q₃ / √2 = (0, ln 2)`, `K₃ = (0, 0)`, and `V₃ = (4, 4)`. Store the third K and V pair in the cache.

Compare the new query with all three keys. The scores are `0, ln 2, 0` and their exponentials are `1, 2, 1`. Dividing by the sum, 4, gives weights of `¼, ½, ¼`.

```{.text .ascii-diagram role="img" aria-label="Step 3 reuses two key and value pairs and appends a third. Q3 yields three new weights. The weights for Q2 are not stored in the KV cache."}
Position         1           2           3

Q2 weights      3/4         1/4
Step 2 cache  [K1, V1]    [K2, V2]
                 |           |       new pair
                 v           v           v
Step 3 cache  [K1, V1]    [K2, V2]    [K3, V3]
Q3 weights      1/4         1/2         1/4
```

`¼ × (4, 0) + ½ × (0, 8) + ¼ × (4, 4) = (2, 5)`

The weight on position 1 changed from ¾ to ¼ even though its key and value stayed the same. The cache saved us from recomputing two K and V pairs. We still had to compare the new query with their keys. [How the KV cache works](https://huggingface.co/docs/transformers/cache_explanation)

**In practice.** With full attention, KV-cache memory grows with the number of cached positions, layers and K/V heads, the vector dimension, and the number of bytes per element. GPU inference often keeps the cache in GPU memory. CPU inference uses system RAM.

### FlashAttention and PagedAttention {#10a-flash-paged-attention}

These optimizations address different costs of processing long sequences.

- **FlashAttention** computes exact attention in blocks, reducing traffic to and from GPU memory. Its speedup depends on sequence length, hardware, and implementation. [Dao et al., FlashAttention](https://arxiv.org/abs/2205.14135)
- **PagedAttention** stores the KV cache in blocks allocated as a sequence grows. This reduces wasted memory when serving requests of different lengths and allows shared blocks to be reused. [Kwon et al., PagedAttention](https://arxiv.org/abs/2309.06180)

!!! analogy "Everyday analogy"
    A cook brings enough ingredients for several portions from the pantry and prepares them in batches. FlashAttention similarly works in blocks to reduce data transfers. For PagedAttention, picture a stockroom that assigns identical bins as an order grows. Its last bin may be only partly full. Once the order ships, other orders can use its bins.

**In practice.** The model and runtime settings determine the supported length. To measure a benefit, record memory use, time to first token, and throughput at the request lengths and concurrency you expect.

---

## 11. Context Window {#11-context-window}

The **context window** is the maximum sequence length, measured in tokens, available to the model at once. The prompt and generated response both take up space.

These examples come from Ollama’s library sorted by popularity. Each listed tag was updated between November 11 and December 11, 2026. The window sizes use the figures published for those tags. [Ollama library](https://ollama.com/library?sort=popular)

| Ollama model tag | Advertised context window (tokens) |
| --- | --- |
| [`qwen3.8:27b-dflash2-nvfp4`](https://ollama.com/library/qwen3.8/tags) | 256K |
| [`qwen4:35b-a3b`](https://ollama.com/library/qwen4/tags) | 1M |
| [`inkling-2-mini:26b-a5b`](https://ollama.com/library/inkling-2-mini/tags) | 1M |
| [`medgemma2:e4b`](https://ollama.com/library/medgemma2/tags) | 128K |
| [`medgemma2:26b`](https://ollama.com/library/medgemma2/tags) | 256K |
| [`molmo3:4b`](https://ollama.com/library/molmo3/tags) | 16K |

One MedGemma 2 variant has twice the context window of the other. When running locally, also check how many tokens Ollama allocated on your machine. Load the model and run `ollama ps`. The `CONTEXT` column shows the window for that run. For example, if it reads 32,768, a 40,000-token request already exceeds the window even if the model card lists 256K. [How Ollama allocates context](https://docs.ollama.com/context-length)

**What happens when the input is too long?** The interface decides. For example, in the OpenAI Responses API, `truncation=disabled` returns a 400 error for oversized input. With `auto`, the service can drop earlier conversation items. Count the input including the template and leave room for the answer. [The truncation parameter](https://developers.openai.com/api/reference/python/resources/responses/methods/create)

---

## 12. Perplexity {#12-perplexity}

Perplexity measures how surprising a text is to a model. Lower perplexity means the model did a better job of predicting the tokens of that text overall.

!!! analogy "Everyday analogy"
    Try predicting the words of a familiar recipe as you uncover them one at a time. After “season to”, you might expect “taste”. An unusual phrase is more surprising. Perplexity summarizes how predictable the tokens were to the model across the whole text. Even a recipe with the quantities mixed up can sound predictable.

**Why use the geometric mean?** Suppose each word in “Snow falls tonight” is one token. Both models see “Snow”. Which one assigns a higher probability to the continuation “falls tonight”?

| Quantity | Model A | Model B |
| --- | --- | --- |
| Probability of “falls” after “Snow” | 0.50 | 0.30 |
| Probability of “tonight” after “Snow falls” | 0.125 | 0.30 |
| Arithmetic mean | 0.3125 | 0.30 |
| Probability of the full continuation | 0.50 × 0.125 = 0.0625 | 0.30 × 0.30 = 0.09 |

A has the higher arithmetic mean. Yet B gives the full continuation a higher probability because the conditional probabilities of successive tokens multiply.

What single probability could we assign to both tokens to get the same product? For A it’s `√0.0625 = 0.25`, and for B it’s `√0.09 = 0.30`. This is the **geometric mean**. For n tokens, take the nth root of the product.

Perplexity is the reciprocal of that mean. A scores `1 / 0.25 = 4` and B scores `1 / 0.30 ≈ 3.33`. In the [training example](#pretraining-next-token) we’ll get the same 4 for A using the mean loss.

To compare per-token perplexities directly, use the same text and tokenization. A different split can change both the number of factors and the degree of the root.

**Connection to [Mirostat](#72-mirostat).** If the mean surprise of the observed tokens is H bits, perplexity is 2 raised to the power H. Factual accuracy requires its own evaluation.

---
