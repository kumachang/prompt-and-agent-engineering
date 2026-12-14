# A classification prompt template {#11_1}

The service has three possible decisions. A known violation is enough to reject a record. If there is no known violation but a required feature is missing, send the record for review. Approval requires all mandatory features to be known and all rules to pass.

```text
## TASK
Classify this record using only the supplied fields.
1. Return {"can_be_used":false} if any known blocking condition holds:
   Famous person = YES, Real photo = NO, Violence = YES,
   Nudity = YES, or Hate symbols = YES.
2. Otherwise return {"can_be_used":null} if any of those five fields
   is absent or has a value other than YES or NO (including UNKNOWN).
3. Otherwise return {"can_be_used":true}.
Person count and Face visible do not affect the decision.
Return only the JSON object.

## INPUT
Famous person: YES
Real photo: YES
Violence: UNKNOWN
Nudity: NO
Hate symbols: NO
```

Here the answer is `{"can_be_used":false}`. An unknown violence field cannot undo an already established reason for rejection. The application routes `null` to a human reviewer. Agree on these meanings with whoever consumes the result.

Each row sets the two fields shown. Keep `Real photo` at YES and both `Nudity` and `Hate symbols` at NO. We compared the expected decisions with [Qwen3.5-4B Q6_K](#prompt-order-reproduction) in a separate run. We sent the block above without a trailing newline to `/completion`, using the control settings and the schema below.

| Famous person | Violence | Expected | Qwen |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | line removed | `null` | **`true`** |
| NO | NO | `true` | `true` |

In the third row the server returned valid JSON, but the model approved publication with a required field missing. Removing the line leaves the check unresolved. Only the fourth row explicitly confirms `Violence: NO`. Compare both the field type and the value against the reference.

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

The [experiment with fully labeled records](#103-classification-gbnf-json-schema) needed only two values. Here the application needs a third state.

**Once the fields have been extracted**, the application can check the decision without a model. The function first looks for a known reason to reject the record, then checks for missing information. Reversing those steps would incorrectly send the first row for human review.

**Before you start.** Save the function in `policy.py`. In the same folder run `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"`. Expect `None False`. This checks the rules on two Python dictionaries locally, without a model server.

```python
def decide(record):
    blocking = {"Famous person": "YES", "Real photo": "NO",
                "Violence": "YES", "Nudity": "YES", "Hate symbols": "YES"}
    if any(record.get(k) == v for k, v in blocking.items()):
        return False
    if any(record.get(k) not in ("YES", "NO") for k in blocking):
        return None
    return True
```

Python’s `None` becomes `null` in JSON. Evaluate the accuracy of field extraction separately.

!!! analogy "Everyday analogy"
    A parcel labeled as containing prohibited goods is rejected even if nobody recorded its weight. If the contents are permitted but the required weight is missing, weigh it first. An empty field for an optional gift card does not hold up shipping.

## Adapting the template {#10_1}

<span id="102"></span><span id="104"></span>**Preserve meaning when extracting fields.** Use `UNKNOWN` when information is missing. `NO` means the feature was checked and found to be absent.

<span id="103-override-"></span><span id="105"></span>**Resolve conflicts between rules.** Specify which feature alone is sufficient for rejection. Test a record where every other field favors approval.

<span id="101"></span><span id="106"></span>**Change one thing at a time.** In the first comparison, move the entire data block. Test moving a single field within it in a separate comparison.

<span id="107-chain-of-thought"></span>**Keep evidence you can verify.** If the application needs a reason, ask for the rule name or a quotation from the input record. Check the quotation against the source. The schema above permits only `can_be_used`. To include `rule` or `evidence`, extend the schema and update the response check, or request the explanation separately.
