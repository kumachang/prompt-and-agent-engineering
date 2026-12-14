# Appendix: concept map {#vi}

Choose a term or task to jump to its section in the book.

!!! map-legend ""
    - **Architecture**{.cat-arch}
    - **Training**{.cat-train}
    - **Prompt engineering**{.cat-prompt}
    - **Generation**{.cat-gen}
    - **Quality and safety**{.cat-quality}
    - **RAG and data**{.cat-rag}
    - **Modern model capabilities**{.cat-modern}
    - **Production practices**{.cat-prod}

!!! concept-group cat-arch "Model architecture"
    - [1. Transformer](#1-transformer)
    - [2. Token / Subword](#2-token-subword)
    - [3. Tokenizer](#3-tokenizer-tokenization)
    - [4. BPE](#4-bpe-byte-pair-encoding)
    - [5. BOS / EOS / PAD](#5-bos-eos-pad-tokens)
    - [6. Embedding](#6-embedding)
    - [7. Positional Encoding](#7-positional-encoding)
    - [8. Attention](#8-attention-self-attention)
    - [9. Multi-Head Attention](#9-multi-head-attention)
    - [10. KV Cache](#10-kv-cache)
    - [11. Context Window](#11-context-window)
    - [12. Perplexity](#12-perplexity)
    - [Logits / Softmax](#logits)

!!! concept-group cat-gen "Generation and inference"
    - [13. Inference](#13-inference)
    - [14. Prefill / Decode](#14-prefill-decode-phases)
    - [15. Latency / TTFT](#15-latency-ttft-time-to-first-token)
    - [16. Throughput](#16-throughput-tokenssec)
    - [17. Batch / Continuous Batching](#17-batch-size-continuous-batching)
    - [18. Speculative Decoding](#18-speculative-decoding)
    - [19. Beam Search](#19-beam-search)
    - [20. Token Probability](#20-token-probability-log-probability)
    - [Sampling](#sampling)

!!! concept-group cat-train "Training and adaptation"
    - [Pretraining and the loss function](#pretraining-next-token)
    - [21. Instruction Tuning](#21-instruction-tuning-instruction-following)
    - [22. RLHF / DPO / PPO](#22-rlhf-dpo-ppo)
    - [23. Fine-Tuning / LoRA](#23-fine-tuning-lora-qlora)
    - [24. Quantization](#24-quantization-gguf-gptq-awq-exl2)
    - [25. Distillation](#25-distillation)
    - [26. MoE](#26-mixture-of-experts-moe)
    - [27. Catastrophic Forgetting](#27-catastrophic-forgetting)
    - [28. Overfitting / Underfitting](#28-overfitting-underfitting)
    - [29. Benchmark](#29-benchmark-mmlu-humaneval-gsm8k)
    - [29a. Training data](#29a-training-data)

!!! concept-group cat-prompt "Prompt engineering in practice"
    - [Task definitions and acceptance criteria](#task-acceptance)
    - [Message roles and trust boundaries](#messages-trust)
    - [30. Prompt Template](#30-prompt-template-chat-template)
    - [31. System Prompt](#31-system-prompt)
    - [32. Few-Shot / Zero-Shot](#32-few-shot-zero-shot-one-shot)
    - [33. In-Context Learning](#33-in-context-learning-icl)
    - [34. Chain-of-Thought](#34-chain-of-thought-cot)
    - [34a. Prompting techniques](#34a-advanced-prompting)
    - [35. Multi-Turn](#35-multi-turn-single-turn)
    - [35a. Managing conversation context](#35a-context-management)
    - [36. Token / Rate Limit](#36-token-limit-rate-limit)
    - [37. Prompt Caching](#37-prompt-caching)

!!! concept-group cat-quality "Quality and safety"
    - [38. Hallucination](#38-hallucination)
    - [39. Grounding](#39-grounding)
    - [42. Structured Output](#42-structured-output)
    - [Idempotent tool calls](#tool-idempotency)
    - [43. Tool Use](#43-tool-use-function-calling)
    - [44. Agentic Workflow](#44-agentic-workflow)
    - [45. Scaffold](#45-scaffold-orchestration)
    - [46. Alignment](#46-alignment)
    - [47. Guardrails](#47-guardrails)
    - [48. Safety Filter](#48-safety-filter-content-moderation)
    - [49. Prompt Injection](#49-prompt-injection)
    - [50. Jailbreak](#50-jailbreak)
    - [50a. Privacy and data leakage](#50a-data-privacy)

!!! concept-group cat-rag "RAG and data"
    - [Diagnosing RAG answers and checking citations](#rag-evidence)
    - [40. RAG](#40-rag-retrieval-augmented-generation)
    - [41. Chunking](#41-chunking)
    - [41a. Embeddings for retrieval](#41a-embedding-models-vector-db)
    - [41b. Reranking and hybrid search](#41b-reranking)
    - [Document versions and access rights](#rag-document-lifecycle)
    - [Context Window](#11-context-window)
    - [54. Lost in the Middle](#54-lost-in-middle)

!!! concept-group cat-modern "Modern model capabilities"
    - [51. Reasoning Models](#51-reasoning-models)
    - [52. Multimodality](#52-multimodal)
    - [60. MCP](#60-mcp)

!!! concept-group cat-prod "Production practices"
    - [Checking the evaluation itself](#eval-verifier-quality)
    - [Paired prompt comparisons](#eval-paired-holdout)
    - [Calibration and human review](#calibration-abstention)
    - [Observability and tracing](#observability-trace)
    - [53. Evals](#53-evals)
    - [55. Prompt Chaining](#55-prompt-chaining)
    - [56. Token Economics](#56-token-economics)
    - [57. Model Selection](#57-model-selection)
    - [58. Prompt Versioning](#58-prompt-versioning)
    - [59. Error Handling](#59-error-handling)
    - [Shadow deployment, canaries, and rollback](#production-rollout)

!!! concept-group cat-prod "Agentic software development"
    - [How an agent works in a repository](#agent-loop)
    - [Investigating a persistent failure](#agent-debug-hypotheses)
    - [Choosing an approach for a task](#agent-methods)
    - [Spec-driven development](#agent-spec)
    - [Research and planning before the first edit](#agent-research-plan)
    - [Tokens and context](#agent-context)
    - [Connecting a skill](#agent-skills)
    - [Reviewing a skill update](#agent-skill-provenance)
    - [An agent’s working environment: the harness](#agent-harness)
    - [Turning a manual check into a test](#agent-script-workshop)
    - [Growing a harness from an agent’s one-off scripts](#agent-harness-growth)
    - [API and UI harnesses](#agent-harness-interfaces)
    - [Measuring token savings with a harness](#agent-harness-cost)
    - [Comparing two versions of an agent workflow](#agent-workflow-eval)
    - [Where to put AGENTS.md and what to write](#agent-repo-instructions)
    - [Project layout, specifications, logs, and reviews](#agent-project-records)
    - [When to start the next increment](#agent-entropy-routine)
    - [Checking apparently dead code](#agent-dead-code)
    - [Limits on agent authority](#agent-action-permissions)
    - [Whose identity an external tool uses](#agent-tool-identity)
    - [Comparing two lookup interfaces](#agent-tool-evals)
    - [Collaboration and handoff](#agent-execution)
    - [A Markdown session log](#agent-work-journal)
    - [Resuming work from a log](#agent-resume-journal)
    - [Delivering a change across several sessions](#agent-multi-session)
    - [Recovering an interrupted operation](#agent-recovery)
    - [Acceptance from the store operator’s point of view](#agent-acceptance)
    - [Testing the acceptance checks themselves](#agent-independent-verification)
    - [Controlling codebase entropy](#agent-code-entropy)
    - [Cross-agent review of a change](#agent-cross-review)
    - [Delegating an investigation to a subagent](#agent-delegate-research)

Return to the practical example in the [book’s conclusion](#book-conclusion).

---
