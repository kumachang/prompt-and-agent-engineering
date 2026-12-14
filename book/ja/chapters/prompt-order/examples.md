# 分類の例 {#9_1}

## 例1. レビューの感情と公開の方針 {#1_1}

「Damn delicious! I’ll be back tomorrow.」（めちゃくちゃうまい！ 明日も来ます）。カフェの店主は、お客さまが料理を気に入ったかを知りたがっています。モデレーターに必要なのは別の判断で、このレビューをすぐに公開してよいかどうかです。この例では、編集者が「damn」をレビューが必要な語のリストに入れています。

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

元のレビューに対して期待される応答は次のとおりです。

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

「Damn delicious!」を「Very tasty!」（とてもおいしい！）に置き換えて、リクエストを繰り返します。期待される応答は次のとおりです。

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

どちらの場合も、お客さまは満足しています。順番を試すときは、RULES と INPUT を文面を変えずに入れ替え、3つの欄をそれぞれ別に比べてください。

---

## 例2. 商品の絞り込み {#2_1}

**タスク。** ウェブサイトに商品を表示するかどうかを決めます。認証のない商品は、ほかの条件がどれだけ良く見えても隠さなければなりません。

**商品の説明を使った版**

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

期待される判定は、商品を隠すことです。評価が高くても、認証がないことは覆りません。

**ルールを明示的に並べた版**

アプリケーションは、`Certification` と `In stock` に有効な値が入っていることをすでに確かめています。必須の欄が欠けている記録や不明な記録は、モデルを呼ぶ前に人手のレビューに回します。このチェックがないと、`Otherwise` の分岐が誤って表示を許してしまうことがあります。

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

2つ目のプロンプトでは、在庫の条件が加わり、説明が取り除かれています。これは要件の変更の例です。順番を試すなら、両方の版に両方のルールとすべての欄を残してください。

---

## 例3. 受け取り窓口での荷物の受け付け {#3}

受け取り窓口では、封がそのまま残っている箱だけを受け付けます。アプリケーションは、検品の結果を別の欄として受け取ります。出品者の評価が高くても、検品の代わりにはなりません。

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

期待値は `INSPECT` です。2つ目の版では、欄も語もすべて残したまま、INPUT を RULES の前に移します。`BROKEN` と `INTACT` でも両方の版を実行してください。期待するラベルは `HOLD` と `ACCEPT` です。欄がすでに構造化されているなら、この3つの分岐をチェックするには、ふつうのコードのほうが簡単で安上がりです。モデルが役立ちうるのはその手前で、自由記述の検品報告から特徴を取り出す場面です。

---
