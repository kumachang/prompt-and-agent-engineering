# Training and adapting a model {#iii}

For a first reading, focus on [the task a model learns during training](#pretraining-next-token) and [how instruction examples change its answers](#21-instruction-tuning-instruction-following). Then move on to [defining your own task](#task-acceptance). The adaptation methods below are useful when choosing or fine-tuning a model.

## Learning to predict the next token {#pretraining-next-token}

During autoregressive **pretraining**, a model learns to continue text. The text itself supplies the target tokens, a form of *self-supervised learning*. Suppose “Snow falls tonight” is exactly three tokens. The **inputs** for computing loss are the first two tokens (“Snow”, “falls”). The **targets** are the tokens following them (“falls”, “tonight”). The probabilities below are illustrative.

| Visible at this position | Actual next token | Probability assigned to it | Loss in bits |
| --- | --- | --- | --- |
| Snow | falls | 1/2 | −log₂(1/2) = 1 |
| Snow falls | tonight | 1/8 | −log₂(1/8) = 3 |

Even if the model would have preferred “melts” in the first position, it sees the true prefix “Snow falls” at the second training position. This is *teacher forcing*. A causal mask allows both positions to be computed in one pass without looking ahead at the next token.

With one known target token, the loss at a position is `−log p`, where `p` is the probability assigned to that token. A lower probability gives a larger loss. This is cross-entropy for a known target, or negative log-likelihood (NLL). During training the optimizer uses the loss gradient to adjust model weights.

**From loss to [perplexity](#12-perplexity).** With base-2 logarithms the mean loss in the table is `(1 + 3) / 2 = 2` bits. Raising 2 to that power gives 4. With natural logarithms the mean loss is `ln 4` nats. The inverse operation gives the same result, `exp(ln 4) = 4`. [Causal language modeling](https://huggingface.co/docs/transformers/tasks/language_modeling), [calculating perplexity](https://huggingface.co/docs/transformers/perplexity)

**What changes in SFT and generation?** Supervised fine-tuning can use instruction–reference answer pairs. After “Name the precipitation in ‘Snow falls tonight,’” the target answer might be “snow.” In completion-only training, the question tokens supply context while the loss is computed on answer tokens. At ordinary inference time, there is no reference target or weight update. The decoder selects a new token, which joins the prefix for the next step. [SFT modes](https://huggingface.co/docs/trl/sft_trainer)

```text
position             1                  2
input                Snow               falls
visible prefix       Snow               Snow falls
target from corpus   falls              tonight
loss                 −log₂ P(falls)     −log₂ P(tonight)   (each given its prefix)
```

!!! analogy "Everyday analogy"
    **A strip of paper covering a dictation exercise.** A student sees “Snow” and bets on possible continuations. The teacher reveals the actual word, “falls.” The smaller the bet on it, the larger the loss. For the next bet, the student sees “Snow falls.” When writing a story independently, the student instead continues from the words they themselves have written.

---

## 21. Instruction Tuning / Instruction Following {#21-instruction-tuning-instruction-following}

A base model learns to continue text. A question may elicit an answer, another question in a list, or some other plausible continuation. **Instruction tuning** is additional training that teaches the model to follow instructions.

**For prompt engineering.** With a chat-tuned model, use the message format it saw during training. [Applying a chat template](#30-prompt-template-chat-template)

---

## 22. RLHF / DPO / PPO {#22-rlhf-dpo-ppo}

Suppose two answers address the same question. A reviewer prefers the one that states the product return policy correctly. Such a preference pair can be used in different ways.

- In classical **RLHF**, human comparisons train a reward model. It scores new responses, and a reinforcement learning algorithm such as **PPO** updates the model that produces them.
- **DPO** directly adjusts how strongly the policy favors the chosen answer over the rejected one, relative to a reference model. Labeled preference pairs suffice for this objective, without a separate reward model or an RL loop that generates fresh responses. [DPO paper](https://arxiv.org/abs/2305.18290)

!!! analogy "Everyday analogy"
    You could train a judge on diners’ preferences and then have the judge score new dishes. Or you could show the cook pairs of recipes and indicate which one the diners preferred each time. Both approaches depend on what the diners valued.

Preference tuning changes typical answers and refusals. An individual request can still produce an error.

---

## 23. Fine-Tuning / LoRA / QLoRA {#23-fine-tuning-lora-qlora}

**Fine-tuning** is additional training on specialized data.

- **Full fine-tuning** updates all trainable base-model weights. The weights, gradients, optimizer state, and intermediate computations all need memory. A small model may fit on one device. For a large one, device requirements depend on size, precision, sequence lengths, and available memory.
- **LoRA (low-rank adaptation)** trains low-rank updates for selected layers while freezing the base weights. Adapter size depends on rank, layer count, and matrix dimensions.
- **QLoRA** trains adapters on top of frozen quantized weights. Its authors demonstrated adapter training for a 65-billion-parameter model on one 48 GB GPU. Requirements also depend on sequence length and batch size. [Dettmers et al., QLoRA](https://arxiv.org/abs/2305.14314)

In a linear layer with LoRA, the same input `x` follows two paths. The base matrix `W` stays frozen. Training updates `A` and `B`. For simplicity, set the adapter scale to 1. Disabling a separate adapter leaves just the upper path.

```{.text .ascii-diagram role="img" aria-label="One path applies the frozen matrix W to the input. The other applies A and then B. The layer adds the two outputs."}
           +--> W (frozen) ----> W x ------+
           |                               |
Input x ---+                               +--> (+) --> output
           |                               |
           +--> A --> B -------> B (A x) --+
                trainable matrices
```

First define expected answers and checks. Supply a current source if information is missing. If the model misunderstands the format, clarify the instruction and give examples. When the same error persists across representative cases, consider testing fine-tuning. Instructions and in-context examples remain useful after adaptation.

---

## 24. Quantization (GGUF, GPTQ, AWQ, EXL2) {#24-quantization-gguf-gptq-awq-exl2}

Quantization reduces the precision of numerical representations such as model weights to save memory and potentially speed up inference.

| Format or method | Purpose |
| --- | --- |
| GGUF | A container for weights and metadata. Tensors can have different types, including F16 and quantized types. |
| GPTQ | Post-training weight quantization with an approximation of the error |
| AWQ | Weight quantization informed by activation statistics |
| EXL2 | ExLlamaV2 format with flexible bit rates |

Labels such as Q8, Q5, and Q4 refer to families of schemes with different precision. Actual size and speed also depend on scale factors, the mix of tensor types, and available compute kernels.

!!! analogy "Everyday analogy"
    Rounding board lengths to the nearest centimeter makes a materials list simpler. That precision might be enough for a shelf but leave a joint that doesn’t fit. Check the actual job the measurements will be used for.

Compare original and quantized versions on identical inputs, especially code and tasks requiring exact values. Measure memory and latency on the target hardware.

---

## 25. Distillation {#25-distillation}

In distillation, a student learns to reproduce a teacher model’s behavior. Classical distillation uses the teacher’s probability distribution. In sequence-level distillation, the student trains on complete answers generated by the teacher. The latter requires only prompt–answer pairs. [Kim and Rush, Sequence-Level Knowledge Distillation](https://aclanthology.org/D16-1139/)

---

## 26. Mixture of Experts (MoE) {#26-mixture-of-experts-moe}

In a mixture-of-experts architecture, the model contains several expert subnetworks, but only a subset is active for each token at an expert layer. This supports a large total parameter count with a lower computation cost per token.

!!! analogy "Everyday analogy"
    A large hospital has many specialists. Each patient visits the two or three they need. The hospital has broad expertise, but a small team handles each case.

In Mixtral 8×7B, the router in each MoE layer selects two of eight experts for each token. Shared layers also do work. Active parameter count, memory needed for all weights, and measured latency are distinct quantities. [Mixtral architecture](https://arxiv.org/abs/2401.04088)

---

## 27. Catastrophic Forgetting {#27-catastrophic-forgetting}

When training on new data degrades capabilities learned earlier, the model exhibits **catastrophic forgetting**. This matters during [fine-tuning](#23-fine-tuning-lora-qlora){.term-link}.

**What [LoRA](#23-fine-tuning-lora-qlora) changes.** The base weights stay fixed during adapter training. An active adapter changes the layer’s output, so earlier skills can deteriorate. If the adapter is separate and the base model is unchanged, disabling it restores the original model. [Experiments on forgetting with LoRA](https://arxiv.org/abs/2405.09673)

Compare the model with and without the adapter on two validation sets. Use one for the new task of classifying tickets and the other for the earlier skill of extracting order numbers. If extraction gets worse, add other examples of that task to training and rerun the comparison on the same validation sets. Reserve separate examples of both tasks for the [final evaluation](#eval-paired-holdout).

---

## 28. Overfitting / Underfitting {#28-overfitting-underfitting}

- **Overfitting.** The model performs well on training examples but noticeably worse on unseen examples from the same distribution.
- **Underfitting.** The model has learned too little of the underlying pattern and struggles even on training examples.

!!! analogy "Everyday analogy"
    A student recognizes memorized practice questions but struggles when they are rephrased. This gap between familiar and fresh tasks resembles overfitting. If even the familiar questions are hard, check how much of the material the student has learned.

**Distinguishing overfitting from a change in the data.** Suppose a model [fine-tuned](#23-fine-tuning-lora-qlora) on short tickets in Russian makes mistakes in production. First test it on an independent sample of similar tickets with the same settings. A large gap from training performance suggests overfitting. If it does well on the new sample but fails mostly on long bilingual tickets, check how the mix of requests has changed. Both problems can occur together. [Conditions for comparing datasets](https://developers.google.com/machine-learning/crash-course/overfitting/overfitting)

---

## 29. Benchmarks: MMLU, HumanEval, GSM8K, and others {#29-benchmark-mmlu-humaneval-gsm8k}

Standardized tests measure different model capabilities:

| Benchmark | What it measures |
| --- | --- |
| MMLU | Knowledge in 57 subjects, from physics to law |
| HumanEval | Python code generation |
| GSM8K | Grade-school math word problems |
| HellaSwag | Commonsense completion |
| ARC | Science reasoning |
| TruthfulQA | Truthfulness on questions that invite common misconceptions |

**In practice.** A benchmark gives a broad indication of capability. A higher MMLU score does not tell you which model generates valid JSON more reliably on *your* inputs. Test on your own data.

**Further benchmarks used in 2024–2025**

| Benchmark | What it measures |
| --- | --- |
| GPQA | Graduate-level questions in physics, chemistry, and biology |
| MATH / AMC | Challenging competition mathematics |
| SWE-bench | Fixing real issues from GitHub repositories |
| LiveBench | Refreshes tasks to reduce overlap with training data |
| Chatbot Arena | Collects participants’ paired preferences on answers to their prompts |
| IFEval | Compliance with checkable instructions |
| BigCodeBench | Code generation using libraries and APIs |

**Benchmark saturation.** If almost every candidate solves 99 of 100 tasks, total scores offer little help in choosing a model. Inspect which tasks each model misses and add difficult examples from your service. There is no universal 90% threshold. Sample size, variation in scores, and the differences that matter for your task all count.

**Data contamination.** A task seen during training can inflate the apparent ability to solve new tasks. Fresh questions reduce this risk. Arena users may still pose familiar questions. For your own system, keep a separate holdout set and monitor overlap with tuning data. [LiveBench](https://arxiv.org/abs/2406.19314), [Chatbot Arena](https://arxiv.org/abs/2403.04132)

---

## 29a. How training data shapes model behavior {#29a-training-data data-toc-label="29a. Training data"}

Training data influences which languages, facts, problem-solving styles, and biases a model reproduces. A specific response also depends on the architecture, training objective, preference tuning, available context, and decoding.

**Terms to know**

- A **knowledge cutoff** states a time boundary for training knowledge. It does not imply complete knowledge of earlier events. A current fact can still reach the model in the prompt or from an external source.
- A **tokenization tax** is the extra context space a particular tokenizer uses for comparable text. Compare token counts for translations of the same messages. Results depend on the language, corpus, and tokenizer. The token count alone does not measure answer quality.
- **Data contamination** occurs when [benchmark](#29-benchmark-mmlu-humaneval-gsm8k) test examples enter the training set. This overlap can inflate estimates of performance on new tasks. A match alone cannot establish whether the model recalled a stored answer.
- **Data bias.** If particular political views, cultural contexts, or writing styles dominate training material, a model can reproduce their patterns. Those patterns reflect the data and training process.

**In practice**

- Compare prompts in your working languages on the same tasks. Record input length, errors, and cost.
- For current facts, supply a dated source and verify the answer against it. One error does not establish whether the model saw the fact during training.

A bigger corpus does not guarantee that a specific answer is true. Ground facts the user relies on in an available source and check that it supports the conclusion. [Grounding answers in evidence](#39-grounding)

---
