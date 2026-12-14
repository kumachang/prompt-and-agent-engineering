# 答えの評価をもう少し詳しく {#eval-statistics}

このリファレンスは、比較の不確かさを数値で表すとき、コード生成の指標を選ぶとき、どの答えを人がレビューすべきかを決めるときに使います。[例](#eval-paired-holdout)では、同じ100件の記録で、新しい版が15件の答えを直し、5件を壊しました。平均の改善は10ポイントでした。

**その見積もりはどのくらい安定しているでしょうか？** ペアのブートストラップでは、テストセットと同じ大きさのサンプルを復元抽出で取り出します。選ばれた記録ごとに、両方の版の結果をセットのまま扱います。こうすると、新しい版がどの誤りを直したのかが保たれます。下のコードは、例の表について、おおよその95%パーセンタイル区間を再現します。

**始める前に。** [100件のペアのケース](#eval-paired-holdout)を見てください。80件では2つの版の正誤が一致しているので、それらのペアは差に寄与しません。コードを `bootstrap.py` として保存し、`python3 bootstrap.py` を実行します。データはコードに含まれています。Python 3.12 の標準ライブラリだけで動きます。

```python
from random import Random

# One record’s contribution to the accuracy change: a fix adds 1, a new error subtracts 1.
changes = [0] * 80 + [1] * 15 + [-1] * 5
rng = Random(42)
gains_pp = []
for _ in range(10_000):
    sample = rng.choices(changes, k=len(changes))
    gains_pp.append(100 * sum(sample) / len(sample))
gains_pp.sort()
print(gains_pp[249], gains_pp[9749])  # 2.0 to 19.0 percentage points
```

+2から+19ポイントという区間は、記録が互いに独立しているという仮定のもとで、似たサンプルでの不確かさを表しています。1つのチケットから複数の観測が出ているなら、チケット単位でまるごと再抽出します。対象のユーザー層が違うなら、改めて確かめる必要があります。[ブロックの順番の実験](#2)にある8回の生成は、条件をそろえた1組の記録から得たものです。シードを変えると、既存の入力でのばらつきは測れますが、独立した入力の数は増えません。[NLP における統計的な比較](https://aclanthology.org/P18-1128/)

## LLM の評価役のための採点基準 {#53-eval-rubrics data-toc-label="LLM-as-a-judge の採点基準"}

オペレーターが、Passage 店の A-17 のステータスを尋ねます。評価役には、質問、返信、そしてリクエスト時点でのその店舗と注文番号の記録を渡します。記録がないときは、そのことをはっきり示します。この例では、返信はステータスを示さなければなりません。番号と店舗は省いてもかまいませんが、示す識別子はリクエストと一致していなければなりません。

```
Check the conditions in order. Use the first matching decision.
1. reject if the reply omits the status or explicitly names a different order or store.
2. human_review if the evidence for the requested store and order number
   is insufficient to verify the status at the time of the request.
3. reject if the status conflicts with the confirmed order status.
4. accept if the status matches the confirmed order status.

Give the reason for the decision. Score the properties you can verify from 1 to 5.
Use null for accuracy if it cannot be checked.

1. ACCURACY: Are all claims factually correct?
   5 = all facts are correct
   3 = minor inaccuracies
   1 = major factual errors

2. COMPLETENESS: Does the answer cover all aspects of the question?
   5 = complete answer
   3 = covers the main point but misses details
   1 = incomplete or off topic

3. FORMAT: Does the answer follow the requested format?
   5 = exact match
   3 = minor deviations
   1 = format requirements missed

Return one JSON object with the fields decision, reason, accuracy, completeness, and format.
```

Passage 店の A-17 の記録は “Shipped”（発送済み）ですが、返信には “Ready for pickup”（受け取り可能）とあります。スコアが 1、5、5 で平均が 3.67 になっても、判定は `reject` です。完全性と形式のスコアは、使える答えどうしのどちらを選ぶかを決めるのに役立ちます。

```{.text .ascii-diagram role="img" aria-label="ステータスがない返信や、注文や店舗が明らかに違う返信は却下する。それ以外で証拠が足りなければ人のレビューに回す。証拠が十分なら、ステータスが一致するものだけを受け入れる。"}
返信はステータスを示しているか？
  +-- いいえ: reject
  v はい
返信は別の注文や店舗を挙げているか？
  +-- はい: reject
  v いいえ
リクエスト時点のステータスを確かめられるか？
  +-- いいえ: human_review
  v はい
ステータスは記録と一致するか？
  +-- いいえ: reject
  v はい
accept
```

**記録がない場合**、同じ質問への3つの返信を比べてみます。“I’ll check later”（あとで確認します）は、ステータスがないので `reject` です。“A-71 shipped”（A-71 は発送済み）は、別の注文を挙げているので `reject` です。“A-17 shipped”（A-17 は発送済み）は、ステータスをまだ確かめられないので `human_review` と `accuracy: null` になります。

2人が独立に採点した例で、判定が一致するかを、特に判定の境目に近い例について確かめてください。

## 評価の指標を選ぶ {#53-eval-metrics data-toc-label="評価指標の選び方"}

| タスク | 指標 | 測るもの |
| --- | --- | --- |
| 分類 | 正解率（accuracy）、適合率（precision）、再現率（recall）、F1 | 正しいラベルの割合、陽性と予測したもののうち正しいものの割合、実際の陽性のうち見つけられたものの割合、適合率と再現率の調和平均。[100件のレビューでの例](#48-safety-filter-content-moderation) |
| 抽出 | 完全一致、トークン F1 | 参照解答との完全な一致、またはトークンの重なり |
| 要約 | ROUGE-L、BERTScore | ROUGE-L は最長共通部分列を使います。BERTScore は文脈を踏まえたトークンの表現を比べます。 |
| コード生成 | pass@k | タスクに対する k 個の解答のうち、少なくとも1つがすべてのテストに通る確率の推定値 |
| 自由回答の質問 | 採点基準を使った LLM-as-a-judge | 示した基準にもとづくモデルの評価 |
| 専門家による判断 | 人による評価 | 合意した手順にもとづく人の評価 |

1つのタスクについて5つの解答を生成したとします。2つがすべてのテストに通り、3つが失敗しました。異なる解答のペアは10通りあり、2つとも失敗しているのはそのうち3通りだけです。pass@2 の推定値は `1 − 3/10 = 0.7` です。一般に、試行が n 回、成功が c 回で n ≥ k のとき、`1 − C(n−c, k)/C(n, k)` を使います。n−c < k のときは分子を0として扱います。推定値はタスク全体で平均します。[HumanEval の指標](https://arxiv.org/abs/2107.03374)

誤りの代償が大きいとき、参照解答に異論があるとき、自動チェックがタスクの一部しか見ていないときは、人によるレビューを使います。形式のチェックは、多くの場合、検証器で足ります。口調や出典にもとづいているかについては、どのケースを人がレビューし、どの採点基準を使うかを前もって決めておきます。

評価結果と一緒に[プロンプトのリビジョン](#58-prompt-versioning){.term-link}を残しておけば、テストしたときの正確な文言に戻れます。

---

## 確信度の較正と、人への引き継ぎ {#calibration-abstention}

分類器が `{"label":"allow","confidence":0.95}` を返し、スキーマはそれを受け付けます。0.95 は何を意味するのでしょうか？　このスコアを判断が正しい確率として読む前に、同じようなスコアを、別のラベル付きデータで実際に観測した正解率と比べてください。これで**較正（calibration）**を確かめます。スコアはラベルの対数確率（logprob）から求めることもできます。[次のトークンの確率](#20-token-probability-log-probability)が表すのはテキストの続き方です。この確率が判断の正しさとどう関係するかは、実際に測って確かめる必要があります。

例として、調整用の100件のチケットを考えます。各行は、モデルがそのスコアを出したケースをまとめたものです。

| スコア | チケット数 | 正しいラベル | 観測された正解の割合 |
| ---: | ---: | ---: | ---: |
| 0.60 | 30 | 18 | 60% |
| 0.85 | 40 | 32 | 80% |
| 0.95 | 30 | 28 | 93.3% |

単純な方針では、しきい値以上のラベルを自動で受け入れ、残りを人のレビューに回します（*棄権*、abstention）。**カバー率（coverage）**は、全ケースのうち自動で判断した割合です。**受け入れたケースでのリスク**は、自動で判断したもののうち誤りだった割合です。

| しきい値 | カバー率 | 受け入れたケースでの誤り | レビューに回した数 |
| ---: | ---: | ---: | ---: |
| 0.85 | 70/100 = 70% | 10/70 ≈ 14.3% | 30 |
| 0.95 | 30/100 = 30% | 2/30 ≈ 6.7% | 70 |

誤った承認の代償が特に大きいなら、自動で承認したものの中でそれを別に数えます。しきい値は、許容できるリスクと、人がレビューできる量にもとづいて選びます。しきい値を固定し、ホールドアウトテストで結果を確かめます。小さなグループでの割合はぶれやすいものです。モデルや対象のユーザー層が変わったら、較正を確かめ直してください。[確率の較正](https://proceedings.mlr.press/v70/guo17a.html)、[ドメインシフトのもとでの選択的予測](https://aclanthology.org/2020.acl-main.503/)

!!! analogy "身近なたとえ"
    **フェンスをいつ塗るかを決める。** 天気予報が「晴れる確率90%」と言っています。この数字を判断するには、似たような100日のうち実際に雨が降らなかったのは何日かを考えます。予報に最も自信がある日だけ塗ることにすると、先送りになる作業が増えます。刷毛を手に取る日の割合がカバー率に当たります。そのうち雨で塗装が台無しになった割合がリスクに当たります。

---
