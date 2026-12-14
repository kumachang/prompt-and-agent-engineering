# 4. 文法（GBNF） {#4-grammar-gbnf}

## 4.1 文法がすること {#41-grammar}

GBNF は正しい文字列を記述します。デコーダーは、入れ子の構造も含めて、生成済みの書き出しの構文解析の状態を追跡します。そして、テキストがその状態と矛盾しないトークンだけを許します。文法に従って最後まで生成された出力は、その構文を守っています。外から生成を止めた場合は、クライアントの手元に書き出しの部分しか残らないことがあります。

## 4.2 JSON Schema と構造化出力 {#42-json-schema}

リクエストの形式は、使うエンドポイントに合わせて選びます。

- `/completion` では、`json_schema` か `grammar` を渡します。§10 の[2つの完全なリクエスト](#103-classification-gbnf-json-schema)を見てください。
- `/v1/chat/completions` では、下に示す `response_format` フィールドを、リクエストボディの `messages` と同じ階層に置きます。

llama.cpp は、JSON Schema のうち対応している部分を文法に変換します。省かれる制約もあります。完成したオブジェクトは、そのスキーマに対応した完全なバリデーターで検証してください。[llama.cpp の JSON Schema 対応](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/grammars/README.md#json-schemas--gbnf)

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

## 4.3 貪欲デコーディングとの組み合わせ {#43-greedy}

貪欲デコーディングもランダムサンプリングも、文法を有効にしたまま使えます。貪欲デコーディングは、残った正しい候補の中から先頭を選びます。サンプリングは、フィルターが複数の候補を残せば、別の続きを選ぶことがあります。

### 先頭のトークンが正しくなかったら？ {#_8}

`{"answer":` のあとで `maybe` のスコアが最も高いとします。しかし、このフィールドはブール値でなければなりません。文法のマスクは `maybe` を除外します。llama.cpp がマスクなしで先に候補を試していた場合は、拒否されたあとにマスクをかけて選び直します。どちらの経路でも、正の温度は必要ありません。[候補を検証する順番](#11)

### 生成のあとで確かめること {#_9}

テキストを JSON としてパースし、型とスキーマの制約を確かめます。最後に、値を元のデータと比べます。`false` であるべきところの間違った `true` は、形式上の2つのチェックをどちらも通ってしまいます。

## 4.4 文法の問題をデバッグする {#44-grammar}

1. JSON が途中で切れているなら、停止理由、`n_predict`、使えるコンテキスト、`stop` の文字列を調べます。ストリーミングの応答なら、アプリケーションがすべてのチャンクを受け取ったかも確かめます。
2. 答えは最後まで出たのにフィールドが想定と違うなら、エンドポイント、パラメーター名、使った JSON Schema のキーワードに対応しているかを確かめます。
3. 型は正しいのに値が間違っているなら、正解がわかっている例でプロンプトとデータを試します。top-K を上げるだけでは分類の誤りは直りません。

---
