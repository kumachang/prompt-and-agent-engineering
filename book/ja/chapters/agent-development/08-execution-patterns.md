# エージェントが使えなくなったときに作業を引き継ぐ {#agent-execution}

この引き継ぎでは、受け入れの前の時点のプロジェクトを使います。ディレクトリには、A-17 の検索バグが残った `orders.py` と、[最初の4つのテスト](#agent-script-parity)が入った `test_orders.py` がすでにあります。あなたはバグを再現し、Claude Code に検索の修正を頼みました。サポートに返信しているあいだに、クライアントが利用上限に達したと知らせてきました。エージェントの最後のメッセージは「`find_status` の条件を確認します」でした。変更は保存されたのでしょうか？ テストは実行されたのでしょうか？ 会話からは、どちらもわかりません。

## エージェントが使えるうちに何を残すか {#agent-handoff}

**始める前に。** テストが4つの、別のコピーを使います。テストが5つの版は、この後の章のために取っておきます。Git を使うやり方では、基準となるコミットが必要です。2つのセッションを再現するには、ターミナルを2つ使い、ファイルとログの記録だけを引き渡します。

小さな修正なら、セッションが使えて、必要な証拠がすでにそろっているうちは、同じセッションで続けるのが理にかなっています。エージェントが失敗を再現したらすぐに、コマンドと実際の結果を `md_protocols/` にある Markdown のセッションログに記録してもらいます。ファイルが変わったとき、チェックが終わったとき、開発者にしか答えられない問いにエージェントが行き当たったときにも、記録を1つ足します。こうした節目ごとに数行ずつ残しておけば、思わぬ中断のあとでも作業を再開できます。

## セッションごとに Markdown のログを1つ {#agent-work-journal}

中断のあと、`md_protocols/20261210T101500Z-order-status-claude.md` には次の内容が残っています。この例のファイル名、時刻、リビジョンは説明のためのものです。ファイル名で `order-status` を検索すれば、このタスクの記録がすべて見つかります。[ディレクトリと名前の付け方の決まり](#agent-project-records)

```markdown
# Order status in the selected store

Requirements: [lookup specification](../md_specs/order-status.md).
Working copy: branch order-status, starting commit 7a2c19b.
Sample records and lookup command in orders.py, four checks in test_orders.py.

## 10:15 · Claude Code · Failure reproduced
python3 orders.py --store passage --number A-17 → “Ready for pickup,” exit 0.
Passage’s source record says “Shipped.”
python3 orders.py --store depot --number A-17 → “Ready for pickup,” exit 0, as expected.
Next: check whether find_status tests the store when selecting a row.
```

## 作業を再開する {#agent-resume-journal}

利用枠がもうすぐ戻り、修正を待てるなら、同じセッションに戻ってかまいません。今日中に直す必要があるなら、プロジェクトのコードに使ってよいと認められている、今使えるクライアントを選びます。提供元のメンテナンス中なら、代わりのクライアントがどのサービスを使っているかを確かめます。クライアントの画面が違っても、停止中の同じサービスや、利用枠を使い切った同じアカウントに頼っているかもしれません。

Codex が使えるとします。前のエージェントがまだコマンドを実行中なら、書き込みの権限を渡す前に、終わるのを待つか止めるかします。同じ作業ディレクトリを開きます。新しいセッションが別の場所で動くなら、新しいファイルやログそのものも含め、ローカルの変更も渡す必要があります。ブランチ名を伝えるだけでは、新しいセッションが手に入れられるのは、そのセッションからアクセスできるリポジトリにあるものだけです。元のディレクトリが使えないなら、アクセスできる最後のコピーから始め、そこで何が動くのかを確かめます。

そのクライアントでこのプロジェクトを初めて扱うなら、[プロジェクトを把握するためのプロンプト](#agent-session-warmup)から始めます。そのうえで、中断したタスクを割り当てます。

> `md_protocols/20261210T101500Z-order-status-claude.md` を読んでください。`git status --short --branch`、`git rev-parse --short HEAD`、`git diff HEAD -- orders.py` を確認してください。ファイルは今のところそのままにしておいてください。ログにある2つの検索コマンドを実行し、実際のステータスと、まだ直す必要があることを、短い Markdown のリストにしてチャットで返してください。

**Git のない空のディレクトリから始めた場合は**、Git のコマンドの代わりに、`find_status` を[元のコード](#agent-order-example)と比べるよう頼みます。店舗と番号の両方を比べているかを確かめます。同じ2つの検索を実行します。ブランチとコミットの代わりに、作業コピーのパスを記録します。

差分にはすでに店舗の比較が入っていて、2つのコマンドがどちらも期待どおりのステータスを返したとします。最初のエージェントは修正を保存していたわけです。新しいエージェントにテストを実行してもらい、その結果を自分の Markdown のセッションログ `md_protocols/20261210T110000Z-order-status-codex.md` に記録してもらいます。Passage にまだもう一方の店舗のステータスが出るなら、今再現した失敗から続けるよう頼みます。最初の場合なら、次の記録は次のようになります。

```markdown
# 11:00 UTC · Codex · Checked the edit from the interrupted session
[Requirements](../md_specs/order-status.md) · [Previous session](20261210T101500Z-order-status-claude.md)
Branch order-status, HEAD 7a2c19b. Local orders.py already contains the store comparison.
Repeated both commands from 10:15. Passage → “Shipped,” Depot → “Ready for pickup,” both exit 0.
python3 -m unittest -v test_orders — four checks passed. The change is ready for review.
```

!!! analogy "身近なたとえ"
    朝、台所の流しの下に水たまりを見つけ、「排水トラップから漏れている」とメモして、呼ばれて出かける前に継ぎ目を締めました。夕方、トラップを拭いて乾かし、水を流してみます。新しいしずくが出なければ、継ぎ目はそのままでかまいません。メモからは、どこから始めたかがわかります。水を流せば、どこまで進んだかがわかります。セッションが切れたあとに今のファイルを調べ、A-17 をもう一度検索するのも、これと同じことです。

注文の検索は、繰り返しても問題ありません。**チケットを作る**リクエストを送ったあとでセッションが切れたのなら、まずサービスがそれを受け付けたかどうかを確かめます。[レスポンスが失われたあとの復旧](#agent-recovery) · [大きな変更を複数のセッションに分けて届ける](#agent-multi-session)
