# 実際にラベルを変えたのは何か？ {#2}

Gemma 3n E4B でのモデレーションのタスクについての元の報告では、版 A が有名人に対してときどき `true` を返しました。書かれたルールでは `false` になるはずです。2つのリクエストの間で何が変わったのかを考えてみましょう。

<span id="a"></span>版 **A** は、データ、説明の一文、ルールの順に並べていました。<span id="b"></span>版 **B** はルールをデータの前に移し、説明を取り除きました。つまり、2つのことを同時に変えています。

**説明の影響を試すには。** ルールのブロックとデータのブロックは、どの版でも同じものを使います。追加の一文はデータのブロックの一部として扱い、4つの版をすべて試します。

```{.text .ascii-diagram role="img" aria-label="A と C はデータが先、D と B はルールが先。A と D には説明がある。横に比べると順番の効果、縦に比べると一文の効果がわかる。"}
A <----------------> D
^                    ^
|                    |
v                    v
C <----------------> B

A, C: データが先
D, B: ルールが先
A, D: 説明あり
C, B: 説明なし
```

横に比べると、変わるのは順番だけです（A と D、C と B）。縦に比べると、変わるのは説明だけです（A と C、D と B）。A と B を斜めに比べると、両方の効果が混ざります。区切り、応答の形式、チャットテンプレート、モデル、生成の設定は同じにしておきます。

テストセットでは、どの版にも同じ「それ以外は `true`」という分岐をはっきり書いておきます。`Famous person: NO` の記録と、その記録に合った説明も含めます。組み合わせごとに、誤った許可、誤った拒否、解析できない答えの数を数えます。

**2件の記録で起きたこと。** 各版を Qwen3.5-4B で、2件のテキストの記録を使って試しました。1件は `Famous person: YES`、もう1件は `NO` です。入力はそれらの記録にある特徴で、期待する判定はそれぞれ拒否と許可です。

| 入力 | 期待値 | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| Famous person: YES | false | true | false | true | false |
| Famous person: NO | true | true | true | true | true |

8つの答えはすべて JSON として解析できました。YES の記録では、データが先の2つの版がどちらも誤って公開を許可しました。ルールが先の2つの版は、どちらも正しく止めました。NO の記録では、4つとも正しく公開を許可しました。この2つの例では、追加の一文の有無でラベルは変わりませんでした。誤りの率を見積もるには、両方のクラスについて独立した記録が必要です。元の観察は、別のモデルである Gemma についてのものでした。[ホールドアウトのデータで実験を続ける](#eval-paired-holdout)

本番のチャットで繰り返すなら、モデルとサーバーのバージョン、入力、スキーマ、生成のパラメーター、メッセージの境目を記録します。まず対象のチャットテンプレートの中で A と B を比べ、次に4つの版すべてを使って説明の効果を切り分けます。実際に整形された入力を記録し、誤った許可と誤った拒否を別々に数えてください。上の表が示しているのは、元の `/completion` での実行だけです。

## 実験を再現する {#prompt-order-reproduction}

**始める前に。** リクエストを用意するには、Python 3 と空のフォルダが必要です。送るにはさらに、`sh`、`curl`、空いている 8080 番ポート、そして下に挙げるサーバーとモデルが要ります。[§10](#10) のプロセスがまだ動いていれば、それを使い回してください。[トークンのスコアを比べ](#7_1)終えたら、サーバーを起動したターミナルで Ctrl+C を押します。

Gemma の元のデータブロックは次のとおりでした。ロシア語の見出しは「画像の分析」という意味で、入力の一部です。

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

A では、データの後に `This is a famous person. The image is a real photograph...` が続き、その後にルール `Set can_be_used to FALSE if famous person is detected.` がありました。B では、同じルールが同じデータの前に来て、追加の一文は省かれていました。

**Qwen3.5-4B で対照実験を繰り返す。** 次のリストを、空の作業ディレクトリに `make_requests.py` として保存します。版と記録の組み合わせごとに1つずつ、8つのリクエストのファイルを作ります。たとえば `A-NO.json` を開くと、`Famous person: NO` の欄と、その値についての説明の両方が入っています。説明と記録の間は空行で区切られ、まとめたデータブロックとタスクの間にも空行があります。ブロックの順番は `variants` で決めています。どのリクエストも、[Boolean の欄が1つだけのスキーマ](#103-classification-gbnf-json-schema)を使います。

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

リクエストを実行するには、Python 3、`curl`、[llama.cpp のビルド `8642541`](https://github.com/ggml-org/llama.cpp/commit/8642541b255bfb5dc39cd351a178be09013a55d6)、[Q6_K のモデルファイル](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/blob/e87f176479d0855a907a41277aca2f8ee7a09523/Qwen3.5-4B-Q6_K.gguf)が必要です。再実行に使ったファイルの SHA-256 は `fdedd781c9ce676ab66b018ca247ff78e8a33c98098a822c1e2d5075e7718f66` でした。別のターミナルで、モデルのあるディレクトリから CPU でサーバーを起動します。

```sh
llama-server -m Qwen3.5-4B-Q6_K.gguf --host 127.0.0.1 --port 8080 \
  -ngl 0 -t 4 -tb 4 -c 1024 -np 1
```

`curl -fsS http://127.0.0.1:8080/health` がステータス `ok` を返すまで待ちます。リストを置いたディレクトリで、下のコマンドを実行します。各ファイルは、チャットテンプレートを通さずに、ネイティブの `/completion` エンドポイントへ直接送られます。最後のコマンドは、応答の `content` フィールドから生成された JSON を読み取ります。

```sh
python3 make_requests.py
for file in [ABCD]-NO.json [ABCD]-YES.json; do
  printf '%s ' "$file"
  curl -fsS -H 'Content-Type: application/json' --data-binary "@$file" \
    http://127.0.0.1:8080/completion |
    python3 -c 'import json, sys; print(json.dumps(json.loads(json.load(sys.stdin)["content"])))'
done
```

`can_be_used` を、章の初めの表と見比べてください。再実行では、NO に対して4つの版すべてが `true` を返しました。YES に対しては、A と C が `true`、B と D が `false` を返しました。これは2件の記録についての8つの観察です。

!!! analogy "身近なたとえ"
    台所のテーブルに2枚のメモを残します。買い物リストと、「星印の付いたものだけ買ってきて」という頼みごとです。読む順番で結果が変わるかを知りたければ、言葉は1つも変えずにメモの順番だけを入れ替えます。そこに「牛乳はまだある」と書き足すと、2つのことを同時に変えたことになります。表の4つの版を使えば、追加の説明の効果を順番の効果と切り分けて試せます。
