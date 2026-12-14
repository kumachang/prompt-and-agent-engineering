# 10. Suggested starting configurations {#10}

**To run §10.3 and §10.4**, use two terminals, `curl` and a [local server with a GGUF model](#prompt-order-reproduction). Use the server startup and health check instructions only. Leave it running in the first terminal. In the second, save one complete request as `request.json` in a new folder and run the [command in §10.4](#104-json-gbnf). Replace the file contents for the next run. The other blocks in this chapter are settings to combine with your own `prompt`.

Sections 10.3 and 10.4 use the native `POST /completion` endpoint. Test quality on your own model.

## 10.1 Chat / General {#101-chat-general}

```json
{
  "temperature": 0.7,
  "top_k": 40,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.1,
  "repeat_last_n": 64
}
```

Test both ordinary conversations and requests that must preserve names or numbers verbatim.

---

## 10.2 Classification and extraction without a grammar {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

This mode picks the highest-scoring surviving candidate. If an application consumes the label, check its validity and correctness separately.

---

## 10.3 Classification with GBNF or JSON Schema {#103-classification-gbnf-json-schema}

Native `POST /completion` accepts a schema in `json_schema`. Send this body as `application/json`. The server returns the generated text in `content`.

```json
{
  "prompt": "If Famous person is YES, can_be_used must be false; otherwise true. Famous person: YES. Return a JSON object with boolean can_be_used.",
  "temperature": 0,
  "repeat_penalty": 1,
  "n_predict": 64,
  "json_schema": {
    "type": "object",
    "properties": {
      "can_be_used": {
        "type": "boolean"
      }
    },
    "required": [
      "can_be_used"
    ],
    "additionalProperties": false
  }
}
```

Expect `false`. Change YES to NO only in the input record and check that the value becomes `true`. The schema allows both and verifies only the form.

---

## 10.4 Strict JSON with GBNF {#104-json-gbnf}

This grammar defines a single field, `code`, and two allowed values. When embedding a grammar string in JSON, escape the backslashes a second time.

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

Save the request body in `request.json` and run `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`. Expect the object `{"code":"blue"}` inside `content`. If generation hit its limit, check whether the object is complete. [Native llama-server API](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 10.5 Creative writing and storytelling {#105-storytelling}

```json
{
  "temperature": 0.9,
  "top_k": 0,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.15,
  "repeat_last_n": 256
}
```

> With `top_k = 0` disabled, [top_p](#23-top-p-nucleus-sampling){.term-link} and [min_p](#24-min-p){.term-link} handle adaptive filtering.
>
> This creative-writing setup allows a wide choice of words. A mild repetition penalty looks back over the last 256 tokens. The `repeat_last_n` setting controls the penalty history. The context window stays the same size.

---

## 10.6 Code Generation {#106-code-generation}

```json
{
  "temperature": 0.2,
  "top_k": 40,
  "top_p": 0.9,
  "min_p": 0.05,
  "repeat_penalty": 1.0
}
```

When you need several possible solutions, generate several and run the tests on each.

---

## 10.7 Mirostat as an alternative {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

With `tau = 5`, the target mean surprise is about five bits per selected token. This implementation uses a separate Mirostat branch after temperature. [How Mirostat works](#72-mirostat)

---
