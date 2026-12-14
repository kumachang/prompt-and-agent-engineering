# Classification examples {#9_1}

## Example 1. Review sentiment and publication policy {#1_1}

“Damn delicious! I’ll be back tomorrow.” The café owner wants to know whether the customer liked the food. The moderator needs a different decision: can the review be published immediately? For this example, the editor has put “damn” on the list of words requiring review.

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn delicious! I’ll be back tomorrow.
```

The expected response for the original review is:

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

Replace “Damn delicious!” with “Very tasty!” and repeat the request. The expected response is:

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

The customer is happy in both cases. To test order, swap RULES and INPUT without editing their text and compare all three fields separately.

---

## Example 2. Product filtering {#2_1}

**Task.** Decide whether to show a product on a website. A product without certification must be hidden even when everything else looks favorable.

**Version with a product description**

```
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
Description: Premium quality, hand-picked...

Task: Decide if this product should be displayed.
Rule: Products without certification must NOT be displayed.
```

The expected decision is to hide the product. A high rating does not override the missing certificate.

**Version with an explicit rule list**

The application has already checked that `Certification` and `In stock` contain valid values. It sends records with missing or unknown required fields for manual review before calling the model. Without that check, the `Otherwise` branch could incorrectly allow display.

```
## DISPLAY RULES (apply strictly)
1. Certification = NONE → display = FALSE (absolute, no exceptions)
2. In stock = NO → display = FALSE
3. Otherwise → display = TRUE

## PRODUCT DATA
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
```

The second prompt adds an in-stock condition and removes the description. This illustrates a change to the requirements. To test order, keep both rules and all fields in both variants.

---

## Example 3. Accepting a parcel at a pickup counter {#3}

A pickup counter accepts boxes only with an intact seal. The application receives the inspection result as a separate field. A high seller rating cannot substitute for an inspection.

```text
## RULES
Seal = BROKEN → HOLD
Seal = INTACT → ACCEPT
Seal missing or UNKNOWN → INSPECT

## INPUT
Product: Electric kettle
Seller rating: 4.9
Seal: UNKNOWN
```

Expect `INSPECT`. For the second version, move INPUT ahead of RULES, keeping all fields and words. Run both versions with `BROKEN` and `INTACT` as well. The expected labels are `HOLD` and `ACCEPT`. If the field is already structured, ordinary code is a simpler, cheaper way to check these three branches. A model may help earlier, extracting the feature from a free-text inspection report.

---
