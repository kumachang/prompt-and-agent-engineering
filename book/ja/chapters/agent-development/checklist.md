# エージェントを使ったソフトウェア開発のチェックリスト {#agent-practice-checklist}

最後に終えたタスクから始めます。それぞれのやり方について、コマンド、コードの変更、テストの記録のどこかに証拠がないか探してください。「いつも使っている」を選ぶ前に、そのやり方が当てはまる最近のタスクをほかにもいくつか確かめます。選べる評価は <span data-rating="regular">いつも使っている</span>、<span data-rating="sometimes">ときどき使う</span>、<span data-rating="next">取り入れたい</span>、<span data-rating="unneeded">まだ必要ない</span> です。

| 自分のタスクで何を確かめられるか | 詳しく読む場所 | 自分の評価 |
| --- | --- | --- |
| **進め方を選ぶ。**{data-practice="agent-method-fit"} 最初の編集の前に、どこから始めるかを説明できた。既知の欠陥については、失敗を再現する手段があった。新しい機能で判断が必要なときは、持ち主と一緒にルールと例を `md_specs/` の Markdown の仕様書に記録した。 | [進め方を選ぶ](#agent-method-fit) · [仕様書の例](#agent-spec-example) | |
| **セッションを始める。**{data-practice="agent-repo-instructions"} 新しいエージェントが `AGENTS.md` でプロジェクトのルールを見つけ、`S.MD` のオリエンテーション用プロンプトを使って、どのファイルから読むかを決めた。前の会話を話し直さなくても、タスクを渡せた。 | [プロジェクトのルール](#agent-repo-instructions) · [オリエンテーション用プロンプト](#agent-session-warmup) | |
| **環境と権限。**{data-practice="agent-harness-design"} 変更を確かめるためにエージェントがどのコマンドを実行できるか、どのデータにアクセスできるかを把握している。たとえば、架空の記録と、ファイルを読んでテストを走らせる権限があれば、注文の検索を確かめられる。 | [プロジェクトの環境](#agent-harness-design) · [許可する操作](#agent-action-permissions) | |
| **コンテキストの予算。**{data-practice="agent-context-window"} 問題の診断に役立ったファイルとログの行を示せる。続きの依頼では、エージェントに関係する抜粋と、ログ全体へのパスを渡している。 | [コンテキストに何を入れるか](#agent-context-window) · [タスク全体のコスト](#agent-context-cost) | |
| **受け入れ。**{data-practice="agent-order-criteria"} ユーザーと同じやり方で結果を確かめた。バグ修正には、変更前に失敗し、変更後に通るテストがある。 | [オペレーターに見えるものを確かめる](#agent-order-criteria) · [両方の版を試す](#agent-independent-verification) | |
| **引き継ぎ。**{data-practice="agent-work-journal"} エージェントが利用上限に達しても、別のエージェントが `md_protocols/` にあるタイムスタンプ付きの Markdown のログから、リビジョン、最後のコマンド、観察した結果、次の一手を見つけられる。その記録を使ってチェックを繰り返せる。 | [セッションログ](#agent-work-journal) · [作業を再開する](#agent-resume-journal) | |
| **独立したレビュー。**{data-practice="agent-review-input"} リスクのある変更では、別のエージェントが具体的な失敗のシナリオを確かめ、`md_reviews/` に Markdown のレポートを保存した。そのレポートを使って、指摘を再現し、修正を確かめられる。 | [レビュー担当への渡し方](#agent-review-input) · [レビューの観点を選ぶ](#agent-review-example) | |
| **重複を抑える。**{data-practice="agent-entropy-routine"} 自分が変えたルールを、コードのほかのどこが実装しているかを確かめた。使い捨てのスクリプトをまとめたなら、新しいテスト一式が元のケースをすべてカバーしていることを示せる。 | [重複を見つける](#agent-entropy-signals) · [使い捨てのスクリプトから作業環境へ](#agent-harness-growth) | |
| **次のインクリメントへの準備。**{data-practice="agent-increment-readiness"} 新しいシナリオをエンドツーエンドで確かめ、既存のチェックを走らせ直し、ルールが取り決めたモジュールにとどまっていることを確かめた。 | [立ち止まるとき](#agent-entropy-routine) · [受け入れチェックそのものを試す](#agent-independent-verification) | |
| **繰り返せる手順。**{data-practice="agent-skill-authoring"} 毎回一から説明していたチェックについて、`SKILL.md` にスキルを書いた。新しいセッションで、エージェントが指示を見つけ、チェックを走らせ、期待どおりの結果を得た。 | [スキルを書く](#agent-skill-authoring) · [役に立っているかを評価する](#agent-workflow-eval) | |

次のタスクでは、具体的な遅れや間違いを防げたはずの変更を1つ選びます。たとえば Codex が利用上限に達し、Claude Code で調査をたどり直すのに30分かかったとします。それなら、引き継ぎ用のログを残すことから始めましょう。次の機会に、新しいエージェントがその記録を使って、最後のチェックを1回目で繰り返せるかを見てください。
