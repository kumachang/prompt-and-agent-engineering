# A closer look at evaluating answers {#eval-statistics}

Use this reference to quantify uncertainty in a comparison, select a code-generation metric, or decide which answers need human review. In the [worked example](#eval-paired-holdout), the new version fixed 15 answers and broke five on the same 100 records. The average gain was ten percentage points.

**How stable is that estimate?** In a paired bootstrap, draw a sample of the same size as the test set, with replacement. Keep both versions’ outcomes together for each selected record. This preserves which specific mistakes the new version fixed. The code below reproduces an approximate 95% percentile interval for the example table.

**Before you start.** Look at the [100 paired cases](#eval-paired-holdout). The two versions agreed on correctness in 80 cases, so those pairs contribute zero to the difference. Save the code as `bootstrap.py` and run `python3 bootstrap.py`. The data are included. The Python 3.12 standard library is sufficient.

```python
from random import Random

# One record’s contribution to the accuracy change: a fix adds 1, a new error subtracts 1.
changes = [0] * 80 + [1] * 15 + [-1] * 5
rng = Random(42)
gains_pp = []
for _ in range(10_000):
    sample = rng.choices(changes, k=len(changes))
    gains_pp.append(100 * sum(sample) / len(sample))
gains_pp.sort()
print(gains_pp[249], gains_pp[9749])  # 2.0 to 19.0 percentage points
```

The interval from +2 to +19 percentage points describes uncertainty for similar samples under the assumption that records are independent. If one ticket produced several observations, resample entire tickets. A different audience requires a fresh check. The eight generations in the [block-order experiment](#2) come from one controlled pair of records. Changing the seed measures variation on an existing input without increasing the number of independent inputs. [Statistical comparison in NLP](https://aclanthology.org/P18-1128/)

## Rubrics for an LLM judge {#53-eval-rubrics data-toc-label="Rubrics for LLM-as-a-judge"}

An operator asks for the status of A-17 at Passage. Give the judge the question, the reply, and the record for that store and order number at the time of the request. Flag a missing record explicitly. In this example a reply must give a status. It may omit the number and store, but any identifiers it gives must match the request.

```
Check the conditions in order. Use the first matching decision.
1. reject if the reply omits the status or explicitly names a different order or store.
2. human_review if the evidence for the requested store and order number
   is insufficient to verify the status at the time of the request.
3. reject if the status conflicts with the confirmed order status.
4. accept if the status matches the confirmed order status.

Give the reason for the decision. Score the properties you can verify from 1 to 5.
Use null for accuracy if it cannot be checked.

1. ACCURACY: Are all claims factually correct?
   5 = all facts are correct
   3 = minor inaccuracies
   1 = major factual errors

2. COMPLETENESS: Does the answer cover all aspects of the question?
   5 = complete answer
   3 = covers the main point but misses details
   1 = incomplete or off topic

3. FORMAT: Does the answer follow the requested format?
   5 = exact match
   3 = minor deviations
   1 = format requirements missed

Return one JSON object with the fields decision, reason, accuracy, completeness, and format.
```

The Passage record for A-17 says “Shipped,” while the reply says “Ready for pickup.” Even with scores of 1, 5, and 5 averaging 3.67, the decision is `reject`. Completeness and format scores help you choose between usable answers.

```{.text .ascii-diagram role="img" aria-label="Reject a missing status or an explicit order or store mismatch. Otherwise send insufficient evidence to human review. With sufficient evidence, accept only a matching status."}
Does the reply give a status?
  +-- no ----------------------------------> reject
  v yes
Does it name a different order or store?
  +-- yes ---------------------------------> reject
  v no
Can we verify the status at request time?
  +-- no ----------------------------------> human_review
  v yes
Does the status match the record?
  +-- no ----------------------------------> reject
  v yes
accept
```

**If the record is missing**, compare three replies to the same question. “I’ll check later” gets `reject` for omitting the status. “A-71 shipped” gets `reject` for naming another order. “A-17 shipped” gets `human_review` and `accuracy: null` because the status cannot yet be verified.

Check agreement on examples independently scored by two people, especially near the decision threshold.

## Choosing an evaluation metric {#53-eval-metrics data-toc-label="Choosing an evaluation metric"}

| Task | Metric | What it measures |
| --- | --- | --- |
| Classification | Accuracy, precision, recall, F1 | Fraction of correct labels, fraction of positive predictions that are correct, fraction of actual positives found, and the harmonic mean of precision and recall. [Worked example with 100 reviews](#48-safety-filter-content-moderation) |
| Extraction | Exact match, token F1 | Exact agreement or token overlap with a reference |
| Summarization | ROUGE-L, BERTScore | ROUGE-L uses the longest common subsequence. BERTScore compares contextual token representations. |
| Code generation | pass@k | Estimated probability that at least one of k solutions to a task passes all its tests |
| Open-ended questions | LLM-as-a-judge with a rubric | A model’s assessment against stated criteria |
| Expert assessment | Human evaluation | People’s ratings using agreed instructions |

Suppose five solutions were generated for one task. Two passed all tests and three failed. There are ten possible pairs of distinct solutions, and only three contain two failures. The pass@2 estimate is `1 − 3/10 = 0.7`. In general, with n attempts, c successes, and n ≥ k, use `1 − C(n−c, k)/C(n, k)`, treating the numerator as zero when n−c < k. Average the estimates across tasks. [HumanEval metric](https://arxiv.org/abs/2107.03374)

Use human review where an error is costly, the reference answer is disputed, or an automated check covers only part of the task. A validator often suffices for format. For tone or grounding in a source, decide in advance which cases people will review and which rubric they will use.

Keep the [prompt revision](#58-prompt-versioning){.term-link} with the evaluation results so you can return to the exact wording you tested.

---

## Calibrating confidence and deferring to a person {#calibration-abstention}

A classifier returns `{"label":"allow","confidence":0.95}`, and the schema accepts it. What does 0.95 mean? Before interpreting the score as the probability of a correct decision, compare scores like it with observed accuracy on separate labeled data. This tests **calibration**. A score can also be derived from label logprobs. [Next-token probability](#20-token-probability-log-probability) describes text continuation. Its relationship to decision correctness must be measured empirically.

Here is an illustrative tuning set of 100 tickets. Each row groups cases for which the model gave the indicated score.

| Score | Tickets | Correct labels | Observed fraction correct |
| ---: | ---: | ---: | ---: |
| 0.60 | 30 | 18 | 60% |
| 0.85 | 40 | 32 | 80% |
| 0.95 | 30 | 28 | 93.3% |

A simple policy accepts a label automatically at or above a threshold and sends the rest for human review (*abstention*). **Coverage** is the fraction of all cases decided automatically. **Risk among accepted cases** is the error rate within those automatic decisions.

| Threshold | Coverage | Errors among accepted cases | Sent for review |
| ---: | ---: | ---: | ---: |
| 0.85 | 70/100 = 70% | 10/70 ≈ 14.3% | 30 |
| 0.95 | 30/100 = 30% | 2/30 ≈ 6.7% | 70 |

If a false approval is especially costly, count it separately among automatic approvals. Choose the threshold based on acceptable risk and human review capacity. Fix it and confirm the result on a held-out test. Rates in small groups are noisy. Recheck calibration when the model or audience changes. [Probability calibration](https://proceedings.mlr.press/v70/guo17a.html), [selective prediction under domain shift](https://aclanthology.org/2020.acl-main.503/)

!!! analogy "Everyday analogy"
    **Deciding when to paint a fence.** A forecast gives a 90% chance of dry weather. To judge that number, ask how many out of a hundred comparable days actually stayed dry. Painting only on days with the most confident forecasts postpones more work. The fraction of days you pick up a brush resembles coverage. The fraction of those paint jobs ruined by rain resembles risk.

---
