# Reference: document retrieval and protocols {#technology-reference}

If an answer disagrees with a document, start by [checking the citation](#rag-evidence). This reference supports the next two decisions: how to configure retrieval, and how to connect observability or an external service.

## 41a. Embedding models and vector databases {#41a-embedding-models-vector-db data-toc-label="41a. Embedding models and vector databases"}

[RAG](#40-rag-retrieval-augmented-generation) can use lexical search, vector search, or both. For retrieval with dense [vectors](#6-embedding), choose how to encode documents and queries, where to store the vectors, and how to measure similarity.

### Embedding models {#41a-embedding-models}

A retrieval embedding model learns to place related queries and passages near one another in vector space. Many systems use a separate model for this step.

The dimensions below come from model cards checked on December 10, 2026. Vectors with the same number of coordinates can still belong to incompatible spaces. When changing models, check that the query and document encoders are compatible and measure Recall@k on queries with known relevant passages.

| Model | Dimensions | Details |
| --- | ---: | --- |
| `text-embedding-3-small` / `text-embedding-3-large` | 1,536 / 3,072 by default | The API supports shorter embeddings for these models. [OpenAI documentation](https://developers.openai.com/api/docs/guides/embeddings) |
| `voyage-3` | 1,024 | Multilingual retrieval. [Voyage AI documentation](https://docs.voyageai.com/docs/embeddings) |
| `BAAI/bge-m3` | 1,024 | Also supports retrieval representations other than its dense vector. [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3) |
| `intfloat/e5-mistral-7b-instruct` | 4,096 | Format the search query with an instruction describing the task. [E5-Mistral model card](https://huggingface.co/intfloat/e5-mistral-7b-instruct) |
| `embed-multilingual-v3.0` | 1,024 | The `light` variant of the same generation has 384 dimensions. [Cohere reference](https://docs.cohere.com/docs/cohere-embed) |

**Similarity metrics**

- **Cosine similarity** is the cosine of the angle between two nonzero vectors and lies in [−1, 1]. The unit vectors (1, 0) and (−1, 0) have similarity −1. Normalizing length leaves direction unchanged.
- **Dot product** takes both direction and length into account. For unit vectors it equals cosine similarity. Check whether your search service reports raw similarity, distance, or a transformed score.
- **Euclidean distance** is the ordinary distance between points. Smaller values mean closer points.

**In practice.** When comparing embedding models, measure how often the required passage appears in the top k results for your queries. If retrieval finds it but the prompt omits it, check the subsequent [passage selection](#rag-evidence).

### Vector databases {#41a-vector-db}

Vector search finds nearest neighbors, for example the ten passages whose vectors are closest to a question vector. You can use an index library, a dedicated store, or an extension to an existing database. PostgreSQL with pgvector supports both similarity search and field equality checks.

| Store or library | Type | Characteristics |
| --- | --- | --- |
| FAISS | Vector index library | Save and load CPU indexes with `write_index` and `read_index`. Move GPU indexes to the CPU before writing them. The application supplies server access and transactions. [FAISS documentation](https://github.com/facebookresearch/faiss/wiki/Index-IO%2C-cloning-and-hyper-parameter-tuning) |
| Chroma | Embeddable database | A straightforward option for prototypes and small projects |
| Pinecone | Cloud service | Managed service that handles administration and scaling |
| Qdrant | Open-source server | Implemented in Rust, with filtering and an emphasis on performance |
| Weaviate | Open-source server | Embedding model integrations and hybrid search |
| pgvector | PostgreSQL extension | Can use your existing PostgreSQL database |

**Example of [RAG](#40-rag-retrieval-augmented-generation) with dense vectors.** Split documents into [chunks](#41-chunking), encode them, and index the vectors. Encode the query in a compatible space, retrieve nearby chunks, and select context for the model.

---

## 41b. Reranking and hybrid search {#41b-reranking}

If irrelevant passages rank highly or retrieval misses product codes, compare two changes: reranking the retrieved candidates and adding keyword search.

### Reranking {#41b-reranking-detail}

After initial retrieval, a **reranker** scores the candidate passages again in the context of the query.

- A **bi-encoder** computes query and document vectors separately. Document vectors can be prepared during indexing.
- A **cross-encoder** processes the query together with each candidate. This can improve ranking but costs an extra computation per pair.

!!! analogy "Everyday analogy"
    A first assistant quickly selects 20 articles from the catalog by topic. An expert then reads those 20 with your actual question in mind and chooses the five best matches. The assistant resembles a bi-encoder retriever and the expert a cross-encoder reranker.

**Examples of rerankers** include Cohere Rerank, BGE Reranker, Jina Reranker, and Voyage Rerank.

For example, a reranker might choose five passages from 50 candidates. It cannot recover a relevant passage missing from the original 50. Measure top-result quality and added latency on real queries.

### Hybrid search {#41b-hybrid-search}

Hybrid search combines vector and lexical results. For example, BM25 ranks documents by matching terms, taking into account term frequencies and document length. Exact field equality is a separate check.

| Search method | Strengths | Limitations |
| --- | --- | --- |
| **Semantic (embedding)** | Synonyms, paraphrases, and similar meanings | Can miss exact matches, rare terms, and document numbers |
| **Lexical (BM25)** | Matching rare terms, names, and codes in the index | Can miss paraphrases. The analyzer determines how codes split into terms |
| **Hybrid** | Combines rankings based on words and meaning | Requires a ranking combination rule. Measure the benefit on real requests. |

**Example.** Find product `ZX-81` in a catalog that also contains `ZX-18`. For an exact lookup, normalize both codes the same way and compare the entire field. In full-text search the [analyzer](https://www.elastic.co/docs/reference/text-analysis/analysis-standard-analyzer) may split `ZX-81` into `zx` and `81`. Compare the position of the correct product under exact, lexical, and vector search.

**In practice.** Measure candidate recall before reranking and top-result quality afterward. A reranker can promote only a passage it was given.

---

## What an A2A agent card contains {#a2a-reference}

**A2A (Agent2Agent)** is an open protocol for communication between agents. For example, support could ask a pickup-counter agent to find an order’s holding period. In A2A 1.0, an `Agent Card` describes capabilities and lists `supportedInterfaces`. Each interface specifies its address, protocol binding, and version. The client chooses a compatible interface. Even when the card’s signature is verified, the service must separately authorize access to the particular store’s task. [Changes in A2A 1.0](https://a2a-protocol.org/latest/whats-new-v1/)

Look in `skills` for the tasks the agent offers. To check for streaming responses, see whether the card declares `capabilities.streaming = true`. [Agent Card fields](https://a2a-protocol.org/latest/specification/)

!!! analogy "Everyday analogy"
    A directory lists a pickup counter’s address and services, so you can find the right window. To collect a particular parcel, you still need an ID or pickup code.

## Fields to look for in an OpenTelemetry trace {#otel-reference}

**Reading an agent trace in OpenTelemetry.** Pick one operator request. Follow the agent step, model call and tool call within that trace.

| Field | What to check |
| --- | --- |
| `span_id` | Which individual call are you inspecting? |
| `gen_ai.operation.name` | Which operation ran? Look for `chat` for a chat model or `execute_tool` for a tool. |
| `gen_ai.usage.input_tokens` | If available, does the count match the model's usage report? |

Record the conventions version used by your library. Inspect the exported data to confirm that the calls are linked and that credentials and customer data are absent. [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)

Open the search span in the trace tree. Its start and end times give its duration. Its parent reference takes you to the call that started the search. If you have only exported records, find the span in the same trace whose `span_id` matches the search span’s parent ID. [Example of parent and child spans](https://opentelemetry.io/docs/concepts/signals/traces/#traces)

!!! analogy "Everyday analogy"
    A mechanic’s work order lists “diagnostics, 10:00–10:20” and a separate entry for “battery check, 10:03–10:08, part of diagnostics.” The second entry tells you how long the check took and which job it belonged to. Its own entry number helps you find it in the log.
