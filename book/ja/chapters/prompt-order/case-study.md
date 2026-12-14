# What actually changed the label? {#2}

In the original account of a moderation task on Gemma 3n E4B, variant A sometimes returned `true` for a famous person. The stated rule called for `false`. Consider what changed between the two requests.

<span id="a"></span>Variant **A** presented the data, an explanatory sentence, and then the rule. <span id="b"></span>Variant **B** moved the rule before the data and removed the explanation. That changed two things at once.

**How to test the explanation.** Use the same rule and data blocks throughout. Treat the extra sentence as part of the data block and try all four variants.

```{.text .ascii-diagram role="img" aria-label="Data comes first in A and C, the rule comes first in D and B. A and D include the explanation. Compare across for order and down for the sentence."}
                       Data first          Rule first

With explanation           A <----------------> D
                           ^                    ^
                           |                    |
                           v                    v
Without explanation        C <----------------> B
```

Across a row, only the order changes (A and D, C and B). Down a column, only the explanation changes (A and C, D and B). The diagonal comparison of A and B mixes both effects. Keep the separators, response format, chat template, model and generation settings identical.

For the test set, give every variant the same explicit “otherwise `true`” branch. Include records with `Famous person: NO` and an explanation consistent with those records. Count false approvals, false rejections, and unparseable answers for each combination.

**What happened on two records.** Each variant was tested on Qwen3.5-4B with two text records. One said `Famous person: YES` and the other `NO`. The inputs were the features in those records. The expected decisions were rejection and approval, respectively.

| Input | Expected | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| Famous person: YES | false | true | false | true | false |
| Famous person: NO | true | true | true | true | true |

All eight answers parsed as JSON. For the YES record, both data-first variants incorrectly allowed publication. Both rule-first variants correctly blocked it. For the NO record, all four correctly allowed publication. The extra sentence did not change the label in these two examples. Estimating error rates requires independent records of both classes. The original observation concerned a different model, Gemma. [Continuing the experiment on held-out data](#eval-paired-holdout)

To repeat this in a production chat, record the model and server versions, inputs, schema, generation parameters, and message boundaries. Compare A and B inside the target chat template, then use all four variants to isolate the effect of the explanation. Record the actual formatted input and count false approvals and false rejections separately. The table above reports only the original `/completion` run.

## Reproducing the experiment {#prompt-order-reproduction}

**Before you start.** To prepare requests you need Python 3 and an empty folder. To send them you also need `sh`, `curl`, port 8080 available and the server and model listed below. Reuse the process from [§10](#10) if it is still running. After [comparing token scores](#7_1), press Ctrl+C in the terminal where you started the server.

The original Gemma data block appeared as follows. Its Russian header means “Image analysis” and is part of the input:

```
[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: YES
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO
```

In A, the data was followed by `This is a famous person. The image is a real photograph...` and the rule `Set can_be_used to FALSE if famous person is detected.`. In B, that rule came before the same data and the extra sentence was omitted.

**Repeating the control run on Qwen3.5-4B.** Save the listing as `make_requests.py` in an empty working directory. It creates eight files, one request for each combination of variant and record. Open `A-NO.json`, for example: it contains both the field `Famous person: NO` and the explanation for that value. A blank line separates the explanation from the record, and another separates the combined data block from the task. The block order is defined in `variants`. Every request uses the same [schema with one Boolean field](#103-classification-gbnf-json-schema).

```python
import json
from pathlib import Path

task = ("## TASK\nIf Famous person is YES, set can_be_used to false. "
        "Otherwise set it to true. Return the JSON object.")
record = """[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: {flag}
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO"""
schema = {"type": "object", "properties": {"can_be_used": {"type": "boolean"}},
          "required": ["can_be_used"], "additionalProperties": False}
settings = dict(json_schema=schema, temperature=0, top_k=1, repeat_penalty=1,
                seed=42, n_predict=64, cache_prompt=False)

for flag, phrase in [("YES", "This is a famous person."),
                     ("NO", "This is not a famous person.")]:
    data = record.format(flag=flag)
    explained = data + "\n\n" + phrase + " The image is a real photograph."
    variants = {"A": (explained, task), "B": (task, data),
                "C": (data, task), "D": (task, explained)}
    for name, blocks in variants.items():
        body = dict(settings, prompt="\n\n".join(blocks))
        Path(f"{name}-{flag}.json").write_text(json.dumps(body, ensure_ascii=False),
                                              encoding="utf-8")
```

To run the requests, you need Python 3, `curl`, [llama.cpp build `8642541`](https://github.com/ggml-org/llama.cpp/commit/8642541b255bfb5dc39cd351a178be09013a55d6), and the [Q6_K model file](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/blob/e87f176479d0855a907a41277aca2f8ee7a09523/Qwen3.5-4B-Q6_K.gguf). The SHA-256 of the file used for the repeat run was `fdedd781c9ce676ab66b018ca247ff78e8a33c98098a822c1e2d5075e7718f66`. In a separate terminal, start the server on CPU from the directory containing the model.

```sh
llama-server -m Qwen3.5-4B-Q6_K.gguf --host 127.0.0.1 --port 8080 \
  -ngl 0 -t 4 -tb 4 -c 1024 -np 1
```

Wait until `curl -fsS http://127.0.0.1:8080/health` returns status `ok`. In the directory with the listing, run the commands below. Each file goes directly to the native `/completion` endpoint without a chat template. The last command reads the generated JSON from the response’s `content` field.

```sh
python3 make_requests.py
for file in [ABCD]-NO.json [ABCD]-YES.json; do
  printf '%s ' "$file"
  curl -fsS -H 'Content-Type: application/json' --data-binary "@$file" \
    http://127.0.0.1:8080/completion |
    python3 -c 'import json, sys; print(json.dumps(json.loads(json.load(sys.stdin)["content"])))'
done
```

Compare `can_be_used` with the table at the start of the chapter. In the repeat run, all four variants returned `true` for NO. For YES, A and C returned `true`, while B and D returned `false`. These are eight observations on two records.

!!! analogy "Everyday analogy"
    You leave two notes on the kitchen table: a grocery list and a request to buy only the starred items. To find out whether reading order matters, swap the notes and keep every word the same. If you also add “we already have milk,” you have changed two things at once. The four variants in the table let you test the extra explanation separately from the order.
