# 分類プロンプトのテンプレート {#11_1}

このサービスには3つの判定があります。わかっている違反が1つあれば、記録を拒否するのに十分です。わかっている違反はないものの、必須の特徴が欠けているなら、記録をレビューに回します。許可するには、必須の特徴がすべてわかっていて、すべてのルールを満たしている必要があります。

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

この場合の答えは `{"can_be_used":false}` です。暴力の欄が不明でも、すでに確定している拒否の理由は覆りません。アプリケーションは `null` を人のレビュー担当に回します。これらの値の意味は、結果を使う側と取り決めておいてください。

表の各行では、示した2つの欄を設定します。`Real photo` は YES、`Nudity` と `Hate symbols` はどちらも NO のままにします。期待する判定を、別の実行で [Qwen3.5-4B Q6_K](#prompt-order-reproduction) と比べました。上のブロックを末尾の改行なしで `/completion` に送り、対照実験の設定と下のスキーマを使っています。

| Famous person | Violence | 期待値 | Qwen |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | 行を削除 | `null` | **`true`** |
| NO | NO | `true` | `true` |

3行目では、サーバーは正しい JSON を返しましたが、モデルは必須の欄が欠けたまま公開を許可しました。行を削除すると、そのチェックは未解決のままになります。`Violence: NO` をはっきり確認しているのは4行目だけです。欄の型と値の両方を、基準と比べてください。

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

[すべての欄にラベルが付いた記録での実験](#103-classification-gbnf-json-schema)では、値は2つで足りました。ここでは、アプリケーションに3つ目の状態が必要です。

**欄を取り出し終えたら**、アプリケーションはモデルなしで判定を確かめられます。この関数は、まず記録を拒否するわかっている理由を探し、次に欠けている情報を確かめます。この順番を逆にすると、1行目の記録が誤って人のレビューに回されてしまいます。

**始める前に。** 関数を `policy.py` に保存します。同じフォルダで `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"` を実行します。`None False` と出れば正解です。これは、モデルのサーバーを使わずに、2つの Python の辞書でルールを手元で確かめるものです。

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

Python の `None` は JSON では `null` になります。欄の取り出しの正確さは、別に評価してください。

!!! analogy "身近なたとえ"
    禁制品が入っていると書かれた小包は、重さが記録されていなくても受け付けを断られます。中身が許可されたものでも、必須の重さが空欄なら、まず量ります。任意のギフトカードの欄が空いていても、発送は止まりません。

## テンプレートを自分の用途に合わせる {#10_1}

<span id="102"></span><span id="104"></span>**欄を取り出すときに意味を保つ。** 情報が欠けているときは `UNKNOWN` を使います。`NO` は、その特徴を確かめた結果、なかったという意味です。

<span id="103-override-"></span><span id="105"></span>**ルールどうしの衝突を解決する。** どの特徴なら、それだけで拒否に十分かを決めておきます。ほかのすべての欄が許可を支持している記録で試してください。

<span id="101"></span><span id="106"></span>**一度に変えるのは1つだけ。** 最初の比較では、データブロックをまるごと動かします。その中の1つの欄だけを動かす試しは、別の比較で行います。

<span id="107-chain-of-thought"></span>**確かめられる根拠を残す。** アプリケーションが理由を必要とするなら、ルールの名前か、入力の記録からの引用を求めます。引用は元の情報と照らし合わせます。上のスキーマで許されているのは `can_be_used` だけです。`rule` や `evidence` を含めるなら、スキーマを広げて応答のチェックも更新するか、説明を別に求めてください。
