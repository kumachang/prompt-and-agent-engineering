# 何が壊れうるかから考える独立レビュー {#agent-cross-review}

エージェントが、検索を簡潔にする変更を提案してきました。`md_protocols/` にある実装担当のログには、Depot の A-17 は引き続き受け取り可能だと書かれています。では、その注文番号を Depot だけが持っている場合、Passage のオペレーターには何が表示されるでしょうか？ 独立したチェックのために、別のセッションを開きます。レビュー対象のリビジョンにアクセスでき、ローカルで Python を実行できるなら、いつものクライアントでも、たとえば Kimi Code CLI でもかまいません。[Kimi Code CLI](https://github.com/MoonshotAI/kimi-code)

## レビュー担当に何を渡すか {#agent-review-input}

エージェントには、元のリビジョン、提案されたリビジョン、差分、オペレーターとの取り決め、実行するコマンドを渡します。作成者の説明について話し合うのは、レビュー担当が自分で結果を得てからにします。まずは依頼を1つ出します。

> Passage のオペレーターに、別の店舗の注文ステータスが見えてしまうかどうかを確かめてください。B-04 を持っているのは Depot だけです。両方の店舗で検索し、結果を `orders.py` の記録と比べてください。店舗ごとに、コマンド、期待するステータス、実際の応答、終了コードを報告してください。Markdown のレポートを `md_reviews/20261210T112000Z-order-status-kimi.md` に保存し、ソースコードは変更しないでください。

食い違いを明らかにした問い合わせは、繰り返し使えます。フォームが変わったなら、店舗の選択から画面のメッセージまでリクエストをたどるようにも頼みます。外部ツールが変わったなら、誰の権限で動くのか、ログに何を書くのかを確かめます。

## 指摘をまとめ、マージするかを決める {#agent-review-decision}

レビュー対象のリビジョンと一緒に、次の課題をエージェントに渡せます。

```text
Check the interface boundaries. Trace one request from store selection to the operator’s message.
For each finding, identify the location, affected user, input, expected result, and observed result.
If you ran an example, give the command. If the finding comes from reading code, name the function and condition.
List unresolved requirements and scenarios you did not check. Save a Markdown report at
md_reviews/20261210T112000Z-order-status-interfaces.md. Include the revision, a link to the spec, and the commands I can use to repeat the check.
```

次は `md_reviews/` にあるファイルからの抜粋で、リビジョンは説明用のものです。ローカルの編集をレビューするときは、アクセスできるスナップショットへのリンクか、そのコミットに対するパッチを添えてください。そうすれば、別のエージェントも同じコードを確かめられます。

```markdown
# Order lookup review · interface boundaries

Revision checked: order-status at commit 82bd913, clean working copy.
Criterion: [return the selected store’s status](../md_specs/order-status.md).
Finding R1 · open. An operator at Passage gets another store’s order status.
Repeat from the project root: python3 orders.py --store passage --number A-17
Expected “Shipped,” exit 0. Observed “Ready for pickup,” exit 0.
The caller in orders.py passes store, but find_status compares only the number.
The CLI was checked. The web form was not run on this revision.
```

指摘は原因と結果ごとにまとめます。2つのエージェントが「検索が店舗を無視している」と指摘したなら、それは1つの欠陥についての2つの観察です。空白の食い違いには、それとは別の入力と修正があります。注文を番号だけで索引できるかどうかでエージェントの意見が分かれたら、2つの A-17 のステータスを順に取得してもらいます。オペレーターに何を見せるべきかという問いは、要件の持ち主と一緒に決着させます。

| レビューの結論 | マージ前にすること |
| --- | --- |
| 条件に違反していることが示された | 実装担当のエージェントに、その入力と観察された失敗を渡します。修正後、レビュー担当にその入力を繰り返してもらい、もう一方の店舗も確かめてもらいます。 |
| 約束したシナリオが抜けている | 今回のリリースに含めるべきかを要件の持ち主に尋ねます。含めるなら、実装とチェックを割り当てます。後回しにするなら、その判断を記録します。 |
| 簡潔にする案が出た、または以前からの欠陥が見つかった | 今回の変更への影響を見極めます。後回しにするなら、担当者と見直す時期を決めます。 |
| 2台のマシンで結果が違う | リビジョン、データ、コマンド、環境を比べます。共通のスナップショットでの再現手順か、残っている疑問を記録します。 |

修正が済んだら、新しいリビジョンを特定します。レビュー担当は自分の例を繰り返します。あなたは最終版でオペレーターのエンドツーエンドのシナリオを走らせ、変更を受け入れるかを決めます。サポートに必要なのは短い結果です。「A-17 について、検証済みの版では Passage で『Shipped』と表示されます。Depot の注文は引き続き『Ready for pickup』と表示されます」。実装担当は、`md_protocols/` にある自分の Markdown のログに修正を記録します。レビュー担当は再チェックを `md_reviews/` に新しい `.md` ファイルとして保存し、元の指摘と修正後のリビジョンへのリンクを付けます。

[プロジェクトの構成](#agent-project-records)を受け入れの証拠と照らし合わせます。`md_specs/order-status.md` から始めましょう。「選んだ店舗を検索する」というルールの横に、`../orders.py`、`../test_orders.py`、`../docs/order-status.md` への相対リンクを足します。オペレーター向けのガイドには、例が1つあれば十分です。`python3 orders.py --store passage --number A-17` は「Shipped」と表示し、終了コード 0 で終わります。仕様のそのルールの横には、次のようなメモを足します。

```markdown
Verified through the CLI. See the [acceptance log](../md_protocols/20261210T111000Z-order-status-acceptance.md)
and [follow-up review](../md_reviews/20261210T114500Z-order-status-recheck.md).
```

1つ目のリンクからは、エンジニアがコマンドと観察された結果を得られます。2つ目のリンクは、検証済みのリビジョンを示し、元の指摘へのリンクを含んでいます。

## 実装担当1人か、独立したレビュー担当か、並行作業か {#agent-work-patterns}

| 体制 | 使う場面 | 渡すもの |
| --- | --- | --- |
| 1つのエージェントが順に作業する | 原因がわからず、どのステップも直前の観察に左右される | オペレーターの報告、架空の注文、期待するステータス。 |
| 実装担当と、別のレビュー担当 | 自分でレビューすると、作成者の見落としを繰り返すおそれがある | 仕様、変更内容、サービスの起動手順。レビュー担当は、ルールに違反する入力を探します。 |
| 2つのエージェントが並行して作業する | 取り決めが合意済みで、変更が別々のファイルにまたがる | 一方には `orders.py` の検索とコマンドを、もう一方には `test_orders.py` のチェックを割り当てます。両方に期待する結果の表を渡します。 |

検索が見つからないときに `None` を返すのに、呼び出し元は例外を期待していると、組み合わせたときに「Order not found」の代わりに `None` という文字がそのまま表示されるかもしれません。それぞれの部品は、食い違った前提で書かれた単体のテストには通ってしまいます。作業を分ける前に、見つからない場合の例を1つ取り決めておきましょう。Git の worktree を分ければ、各エージェントが独立してファイルを編集し、チェックを走らせられます。マージしたら、共通のシナリオを繰り返します。[エージェントのワークフローのパターン](https://www.anthropic.com/research/building-effective-agents) · [Git worktree](https://git-scm.com/docs/git-worktree)

## 調べものを1つ、サブエージェントに任せる {#agent-delegate-research}

倉庫が、検索コマンドに JSON を返してほしいと言っています。あなたはこの変更をメインのセッションで進めています。出力を変える前に、今の形式を誰が読んでいるかを知る必要があります。呼び出し元をたどるのに時間がかかりそうなら、メインのエージェントがその問いを**サブエージェント**に任せられます。サブエージェントとは、限られた問いを調べ、わかったことをメインのセッションに持ち帰る別のエージェントです。関係するスクリプトが1つだとわかっているなら、自分で開いたほうが早く済みます。

> 同じリビジョンで、`orders.py` が表示するテキストを読んでいる呼び出し元を探してください。それぞれについて、ファイルと、形式に依存している行または条件を示してください。テキストを JSON オブジェクトに置き換えるとチェックが壊れる入力を1つ挙げてください。ファイルは変更しないでください。わかったことは、短い Markdown のメッセージでメインのセッションに返してください。まだわからない外部の利用者がいれば、それも書いてください。

答えは[サポート用のスクリプト](#agent-script-inventory)と照らし合わせて確かめられます。たとえば `check-passage.sh` は、行全体を「Shipped」と比べています。A-17 で `{"status":"Shipped"}` を返すと、コマンドが終了コード 0 で終わっても、この比較は失敗します。メインのエージェントはスクリプトを開いて条件を確かめます。これで、テキストをデフォルトのまま残し、倉庫向けに別の JSON モードを提案する理由ができました。サブエージェントはチャットで報告し、メインのエージェントはわかったことを `md_protocols/` の Markdown のログに記録して計画を更新し、どの互換性を保つかはあなたが決めます。[焦点を絞った調査を任せる](https://www.anthropic.com/research/building-effective-agents)

## 変更がいくつもの境界をまたぐとき {#agent-review-example}

局所的な変更なら、1人のレビュー担当がいくつもの問いを受け持てます。共通のサービスとその呼び出し元が一緒に変わるときは、エージェントたちに同じリビジョンと別々の課題を渡します。[指摘を比べる](#agent-review-decision)前に、それぞれに自分の受け持つリスクを独立して調べてもらいます。

```{.text .ascii-diagram role="img" aria-label="1つのリビジョンについて、振る舞い、インターフェース、重複を独立にレビューする。判断の前に指摘を再現する。"}
同じ仕様とリビジョン
  |
  +--> 振る舞い: オペレーターには誰のステータスが見えるか？
  +--> インターフェース: store はどこへ渡るか？
  +--> 重複: 番号はどこで比べられているか？
  |
  v
観察を比べ、失敗を再現する
  |
  v
指摘ごとに対応を決める
```

| 観点 | 何を尋ねるか | 求める証拠 |
| --- | --- | --- |
| アーキテクチャとアンチパターン | 注文番号を入力から応答までたどってください。グローバルな「現在の店舗」のせいで、あるリクエストが別のリクエストに左右されていませんか？ | 判断が行われる箇所、依存の向き、起こりうる失敗のシナリオ。 |
| 実装の網羅 | オペレーターへの約束の1つ1つを、オペレーターが実際に触れられる振る舞いと対応させてください。Passage で見つからなかったあとは何が起きますか？ | ルール、確かめた経路、残っている抜け。 |
| バグと回帰 | 2つの店舗で同じ番号を、そして前後に空白を付けて保存された番号を試してください。 | 最小の入力、期待する出力、実際の出力。 |
| コードとモジュールの簡潔さ | 1つの比較ルールのために、何か所を変えなければなりませんか？ 新しいクラスやモードが正当化されるのは、どの呼び出し元のためですか？ | 具体的な呼び出し元と、振る舞いが同等のもっと簡潔な実装。 |
| インターフェースの境界 | 店舗を渡すのは誰で、注文を見つけるのは誰で、`None` をメッセージに変えるのは誰ですか？ | 境界での入力と出力、そして実際の呼び出し元を使ったチェック。 |
| テストの質 | 壊れた版と直した版を区別できる入力はどれですか？ テストが変わったなら、新しい期待値を正当化する取り決め済みの要件は何ですか？ | 両方の版での対照となる問い合わせと、テストの変更点。[独立した受け入れの例](#agent-independent-verification) |
| 権限とデータ | 外部ツールが関わるなら、オペレーターの店舗へのアクセスを確かめるのは誰ですか？ 実行されるスクリプトや依存関係で何が変わりましたか？ | テストデータを使った、許可される場合と拒否される場合を1つずつ、検証したツールのリビジョン、そして不要なフィールドを含まないログ。 |

[動くサービス](#agent-order-example)と[受け入れのときの5つのテスト](#agent-regression-suite)を別のディレクトリに保存し、`python3 -m unittest -v test_orders` が通ることを確かめます。次は、エージェントが提案しそうな簡潔化の例です。その影響を見るため、コピーの `find_status` の定義だけを置き換えます。

```python
def find_status(orders, store, number):
    key = number.strip().casefold()
    for order_store, order_number, status in orders:
        if order_number.casefold() == key:
            return status
    return None
```

まず、それぞれの観点で自分の観察を書き出してから、次の分析と比べてください。

| レビュー担当 | 観察 | 意味すること |
| --- | --- | --- |
| 振る舞い | `python3 orders.py --store passage --number A-17` は「Ready for pickup」と表示する。期待したのは「Shipped」。 | オペレーターのリクエストで欠陥が再現する。ステータスは存在するが、別の店舗のものである。 |
| インターフェース | コマンドは `store` を渡している。関数は `order_store` も受け取っているが、番号が一致した最初の行を返している。 | これで1つ目の指摘の説明がつく。修正にコマンドのインターフェースの変更は要らない。 |
| 簡潔さ | 問い合わせの番号は `strip().casefold()` を通るが、保存された番号は `casefold()` しか通らない。`depot / b-04` では、プログラムは「Order not found」と表示する。 | これは別の食い違いである。既存の `number_key` のルールなら、比較の両側に使える。 |

**なぜ1つのテストはたまたま通ったのでしょうか？** `" B-04 "` を持っているのは Depot だけです。壊れた関数では、保存された値の空白が、もう1つのバグ、つまり店舗の比較が抜けていることを覆い隠しています。ルールを1つずつ戻しながら、2つの結果を見てください。

| 検索の版 | `depot / b-04` | `passage / B-04` |
| --- | --- | --- |
| 上のコード | Order not found — 間違い | Order not found — 期待どおりだが、空白のおかげにすぎない |
| 番号の比較だけを直した版 | Being packed — 正しい | Being packed — もう一方の店舗のもの |
| 店舗の比較も戻した版 | Being packed — 正しい | Order not found — 正しい |

レビューが終わったら、動く関数に戻して5つのテストをすべて走らせます。[エージェント開発のチェックリスト](#agent-practice-checklist)で振り返りましょう。2回目には、[そのチェックをスキルにします](#agent-skills)。
