# 4. Grammar (GBNF) {#4-grammar-gbnf}

## 4.1 What a grammar does {#41-grammar}

GBNF describes valid strings. The decoder tracks the parse state of the generated prefix, including nested structures. It admits a token only if its text is compatible with that state. An output completed according to the grammar follows its syntax. An external stop can leave the client with only a prefix.

## 4.2 JSON Schema and structured output {#42-json-schema}

Choose the request format for the endpoint you use.

- For `/completion`, provide `json_schema` or `grammar`. See the [two complete requests](#103-classification-gbnf-json-schema) in §10.
- For `/v1/chat/completions`, put the `response_format` field shown below at the same level as `messages` in the request body.

llama.cpp converts the supported subset of JSON Schema into a grammar. Some constraints may be omitted. Validate the completed object with a full validator for your schema. [JSON Schema support in llama.cpp](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/grammars/README.md#json-schemas--gbnf)

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "classification",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "label": { "type": "string", "enum": ["positive", "negative", "neutral"] },
          "confidence": { "type": "number" }
        },
        "required": ["label", "confidence"],
        "additionalProperties": false
      }
    }
  }
}
```

## 4.3 Compatibility with greedy decoding {#43-greedy}

Both greedy decoding and random sampling work with an active grammar. Greedy selects a leader among the remaining valid candidates. Sampling can choose different continuations if the filters leave several.

### What if the leading token is invalid? {#_8}

Suppose `maybe` has the highest score after `{"answer":`, but the field must be Boolean. A grammar mask removes `maybe`. If llama.cpp first tried a candidate without the mask, it retries with the mask after rejection. Neither path requires a positive temperature. [Candidate validation order](#11)

### What to check after generation {#_9}

Parse the text as JSON, then check types and schema constraints. Finally compare the values with the source. A wrong `true` in place of `false` can pass both formal checks.

## 4.4 Debugging grammar problems {#44-grammar}

1. For truncated JSON, inspect the stop reason, `n_predict`, available context, and `stop` strings. Confirm that the application collected every chunk of a streamed response.
2. If the answer completed but fields are unexpected, verify the endpoint, parameter name, and support for the JSON Schema keywords you used.
3. If the types are correct but a value is wrong, test the prompt and data on examples with known answers. Increasing top-K alone will not fix a classification error.

---
