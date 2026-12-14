# 10. 最初に試す設定の例 {#10}

**§10.3 と §10.4 を実行するには**、ターミナルを2つと `curl`、[GGUF モデルを載せたローカルサーバー](#prompt-order-reproduction)を使います。参照先のうち、サーバーの起動とヘルスチェックの手順だけを使ってください。サーバーは1つ目のターミナルで動かしたままにします。2つ目のターミナルでは、新しいフォルダに完全なリクエストを1つ `request.json` として保存し、[§10.4 のコマンド](#104-json-gbnf)を実行します。次の実行ではファイルの中身を入れ替えます。この章のほかのブロックは、自分の `prompt` と組み合わせて使う設定です。

§10.3 と §10.4 では、ネイティブの `POST /completion` エンドポイントを使います。質は自分のモデルで確かめてください。

## 10.1 チャット・一般用途 {#101-chat-general}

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

普通の会話と、名前や数値をそのまま保たなければならないリクエストの両方で試してください。

---

## 10.2 文法を使わない分類と抽出 {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

このモードは、残った候補の中で最もスコアの高いものを選びます。アプリケーションがそのラベルを使うなら、ラベルが有効かどうかと正しいかどうかを別々に確かめてください。

---

## 10.3 GBNF または JSON Schema を使った分類 {#103-classification-gbnf-json-schema}

ネイティブの `POST /completion` は、`json_schema` でスキーマを受け取ります。このボディを `application/json` として送ってください。サーバーは生成したテキストを `content` に入れて返します。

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

期待する値は `false` です。入力のレコードの YES だけを NO に変えて、値が `true` になるかを確かめてください。スキーマはどちらの値も許し、形式だけを検証します。

---

## 10.4 GBNF による厳密な JSON {#104-json-gbnf}

この文法は、`code` という1つのフィールドと、許される2つの値を定義しています。文法の文字列を JSON に埋め込むときは、バックスラッシュをもう一度エスケープします。

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

リクエストボディを `request.json` に保存し、`curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion` を実行します。`content` の中にオブジェクト `{"code":"blue"}` が入っているはずです。生成が上限に達していたら、オブジェクトが閉じているかを確かめてください。[ネイティブの llama-server API](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 10.5 創作と物語 {#105-storytelling}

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

> `top_k = 0` で top-K を無効にしているので、分布に合わせた絞り込みは [top_p](#23-top-p-nucleus-sampling){.term-link} と [min_p](#24-min-p){.term-link} が担います。
>
> この創作向けの設定では、言葉の選び方の幅を広くとります。弱めの繰り返しペナルティを、直近256トークンまでさかのぼってかけます。`repeat_last_n` が決めるのはペナルティの履歴です。コンテキストウィンドウの大きさは変わりません。

---

## 10.6 コード生成 {#106-code-generation}

```json
{
  "temperature": 0.2,
  "top_k": 40,
  "top_p": 0.9,
  "min_p": 0.05,
  "repeat_penalty": 1.0
}
```

解き方の候補がいくつか欲しいときは、いくつか生成して、それぞれでテストを実行してください。

---

## 10.7 別の選択肢としての Mirostat {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

`tau = 5` では、選ばれたトークン1つあたりの驚きの平均の目標はおよそ5ビットです。この実装では、温度のあとに Mirostat の別の分岐を使います。[Mirostat の仕組み](#72-mirostat)

---
