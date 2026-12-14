# 13. Practical tips {#13}

## 13.1 A minimal configuration {#131}

Start with the recommendations for your model. [Choose a starting mode for the task](#12-summary) and save its settings. Change one parameter at a time and repeat the same inputs.

## 13.2 Troubleshooting {#132}

| Symptom | First check | An experiment that distinguishes causes |
| --- | --- | --- |
| A phrase or paragraph repeats | Look for repetition in the input or examples and verify the chat template | On one input, compare the baseline with a change to just one penalty. Check that necessary repeats survive. |
| The text loses coherence | Check template, source data, quantization, and sampling settings | Start with a short, known example using the recommended template. Then vary temperature. |
| JSON cuts off | Inspect the stop reason, output limit, and completeness of the received stream | Save raw output and the stop reason. Parse the completed object. |
| A response field is empty | Does the source contain the value? Does the schema permit an empty string? | Compare two records, one with the value and one without. |
| The model “forgot” a fact | Did the passage reach the actual input after selection and truncation? | Move the same fact closer to the question within the same limit. If absent from the input, fix context assembly. |
| Answers are identical | Check greedy mode, a fixed seed, and the number of valid candidates | Compare the permitted alternatives and run parameters before changing the model. |

## 13.3 Paired offline comparison on a fixed dataset {#133-ab}

1. Prepare [a tuning set and a separate test set](#eval-paired-holdout). Include rare cases where mistakes matter.
2. Run configurations A and B on the same records. Change one parameter, such as temperature. Keep the model revision, runtime, and other settings fixed.
3. To measure variability under random sampling, use the same set of `seed` values for A and B on each input. For example, 40 independent records and three seeds give 120 runs per configuration. You still have only 40 independent records.
4. Compare correctness, format, and answer length in pairs. Measure variability across repeated runs of each input. Check your final choice on held-out data.

---
