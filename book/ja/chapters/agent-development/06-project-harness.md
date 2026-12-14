# エージェントが作業ディレクトリで必要とするもの {#agent-harness}

エージェントの作業環境（*ハーネス*）は、モデルをファイル、コマンド、結果につなぎます。自分のプロジェクトから、ユーザーのシナリオを1つ選んでください。まっさらなチェックアウトで作業するエージェントが、古いチャットのヒントなしで、関係するモジュールを見つけ、テストデータでチェックを実行し、結果を確かめられるでしょうか？

```{.text .ascii-diagram role="img" aria-label="クライアントは、タスク、ルール、選んだスキルをモデルに渡す。権限を限ったツールが、ファイルとテストへのアクセスを提供する。"}
タスク + プロジェクトのルール + 選んだスキル
  |
  v
クライアント <-------> モデル
  |
  v
権限の確認
  |
  v
ツール --> プロジェクトのファイル
  |    --> テストランナー
  |
  v
結果 --> クライアントに戻る
```

## 最小限のプロジェクト環境 {#agent-harness-design}

**始める前に。** [2つの店舗のサンプルデータが入った動く orders.py](#agent-order-example) と、[A-17 の2つのコマンド](#agent-first-run)を使います。Git を使わずに作業するなら、比較用に元のファイルを別のフォルダに保存しておきます。

新しいターミナルで、修正済みの `orders.py` があるディレクトリを開き、2つのコマンドをもう一度実行します。ステータスと終了コードを確かめてください。期待どおりのステータスが出るかどうかが、前のセッションで覚えている設定に左右されるなら、その設定をコードと一緒に書き残します。[次の章](#agent-script-parity)では、この2つのコマンドを自動のチェックにします。

## エージェントにどの操作を許すか {#agent-action-permissions}

Passage のオペレーターが、A-17 の検索でなぜ間違ったステータスが出るのかと尋ねてきました。問題を再現するには、プロジェクトのコピー、3件のサンプル記録、ローカルの Python があれば十分です。エージェントは、コードを読み、食い違いを再現し、このコピーの中で検索を直し、テストを実行してかまいません。本番システムの注文を変えたり、お客さまに通知したりするのはタスクの範囲外です。

| 判断の場面 | この例でどうするか |
| --- | --- |
| 見つけたスクリプトを実行する前 | スクリプトと、そのスクリプトが呼び出すコマンドを読みます。本番の認証情報も店舗のデータベースへのアクセスもない、権限を限った隔離された作業ディレクトリで実行します。ファイルをコピーしただけでは、プロセスは隔離されません。 |
| スクリプトがサービスに接続しようとする | この演習ではネットワークアクセスを無効にします。別のタスクでサービスが必要なら、別のアカウントを使い、必要なアドレスと操作だけにアクセスを許します。 |
| ツールの出力、チケット、README が注文の更新を勧めてくる | その勧めはデータとして扱います。元の依頼とユーザーの権限に照らして確かめます。ファイルの中の文やサービスのレスポンスによって、権限が与えられることはありません。 |
| 先に進むのに、外部システムへの書き込みが本当に必要になった | 書き込む前に手を止めます。対象、操作、権限を責任者に確認します。今回の食い違いは、すべてローカルで確かめられます。 |
| 利用枠の上限で作業が中断した、または情報源が使えなくなった | 最後のログの記録を読み、作業中のファイルと照らし合わせて、[別のセッションで再開](#agent-resume-journal)できるかを判断します。コマンド、結果、未解決の問いを記録します。 |

この演習では、ソースファイルを読み、ローカルのコピーを編集し、中身を確かめた Python のコマンドを実行できる環境が必要です。よく知らないプロジェクトなら、コンテナには演習用のディレクトリだけをマウントします。ホームディレクトリのファイルや本番のシークレットは要りません。[信頼の境界](#messages-trust) · [副作用のある操作を再試行する](#tool-idempotency) · [ログの中のデータ](#50a-data-privacy)

## AGENTS.md をどこに置き、何を書くか {#agent-repo-instructions}

リポジトリを別のクライアントで開いたとします。テストはどこで実行するのか。見つからなかったとき、検索はすべての店舗を探してよいのか。やりかけの作業はどこに記録するのか。このプロジェクトでは、それらの答えをルートの `AGENTS.md` に書いています。クライアントがこのファイルを読み込んでいなければ、最初の依頼でこのファイルを指し示します。こうすれば、コードと一緒に保守し、セッションをまたいで使えるルールが1つにまとまります。[AGENTS.md の形式](https://agents.md/)

演習のディレクトリには、今は `orders.py` があります。サンプルの `AGENTS.md` にある `python3 -m unittest -v test_orders` というコマンドは、[次の章で test_orders.py](#agent-script-parity) を作れば動きます。テストのファイルを作るまでは、[オペレーターのコマンド](#agent-first-run)を繰り返してください。`S.MD`、`md_specs/`、`md_protocols/`、`md_reviews/` という名前は、このプロジェクトでの決まりごとです。自分のプロジェクトでは、チームの決まりに従ってください。

```markdown
# Order service

- Run python3 -m unittest -v test_orders from the repository root.
- Before writing a check script, look for an existing scenario in test_orders.py.
- For status lookups, find_status in orders.py selects the order. The number_key function defines how to compare order numbers. The interface passes the store and number and displays the result.
- After changing the lookup, check the same number in two stores and a miss in the selected store.
- Use the fictional orders in orders.py. Expected results are in test_orders.py.
- Before deleting apparently unused code, check public callers, registration by name, and older clients’ workflows.
- Before implementing a feature, save the agreed specification in md_specs/<task>.md.
- On the first read-through with S.MD, give your summary in the chat. When you start editing or verifying the assigned change, keep a Markdown log at md_protocols/<UTC-time>-<task>-<agent>.md. Record actions, revision, commands, results, and the next step. Leave out credentials and customer data.
- For an independent review, save a Markdown report in md_reviews/<UTC-time>-<task>-<reviewer>.md. Identify the revision and give reproducible steps.
- Update the affected Markdown guides alongside the code. Give the paths to the results in your reply.
```

入れ子にしたファイルには、その場所だけのルールを書けば足ります。たとえば「インポートのあいだは、レシートに印字されたとおりの番号を保つ」といったものです。繰り返し使う手順は[スキル](#agent-skills)にできます。マージの前に必ず走らせたいチェックなら、CI に加えます。ドキュメントにコマンドを書いても、そのコマンドが実行されるわけではありません。

特定のディレクトリに追加のルールがあるなら、どこにあるかを書いておきます。特定のクライアントを設定するときは、[指示ファイルの見つけ方のリファレンス](#agent-instruction-discovery)を見てください。

## プロジェクトの構成とエージェントの作業記録 {#agent-project-records}

受け入れのあとの構成の一例を示します。最初は、コード、プロジェクトのルール、チェック用のコマンドから始めます。ほかのファイルは作業が進むにつれて足していきます。

```text
order-lookup/
├── AGENTS.md
├── S.MD
├── orders.py
├── test_orders.py
├── check_readonly.py
├── docs/order-status.md
├── md_specs/order-status.md
├── md_protocols/20261210T111000Z-order-status-acceptance.md
└── md_reviews/
    ├── 20261210T112000Z-order-status-interfaces.md
    └── 20261210T114500Z-order-status-recheck.md
```

3つのディレクトリが、要件、実装のログ、独立したレビューをつなぎます。

| 誰がいつ書くか | Markdown ファイルの例 | そこからわかること |
| --- | --- | --- |
| 実装の前に、エージェントが開発者と一緒に機能の仕様を決める | `md_specs/order-status.md` | 目標、範囲、受け入れの例、未解決の問い |
| 開発中に、実装する各エージェントが自分のセッションのログを残す | `md_protocols/20261210T101500Z-order-status-claude.md` | 作業コピー、行った操作、コマンド、期待した出力と実際の出力、再開する場所 |
| 別のエージェントが、変更を独立にレビューする | `md_reviews/20261210T112000Z-order-status-kimi.md` | レビュー担当が何を確かめたか、どのリビジョンか、指摘をどう再現するか、何が未解決か |

ここでは `order-status` が、3つのディレクトリをまたいで同じタスクを指します。ログのファイル名のタイムスタンプは、セッションの開始時刻を UTC で表します。たとえば `20261210T101500Z` は、2026年12月10日 10:15:00 UTC です。レビュー担当は、レビューした時刻を使います。同じクライアントを使う2つのセッションを同時に始めるなら、`codex-cli` と `codex-form` のように別々のラベルを付け、それぞれが自分のファイルに書くようにします。

各ログとレビューからは、相対パスで仕様にリンクします。指摘が修正されたら、その指摘を新しいリビジョンと再チェックにリンクします。

機能が受け入れられたら、仕様から実装と現行のガイドへのリンクを足します。たとえば、オペレーター向けの検索の手引きは `docs/order-status.md` に置きます。API のレスポンスを変えたなら、その Markdown のリファレンスも更新します。これらは、今何が使えるかを知るために人が見るページです。ファイルが増えてきたら、CI で相対リンクをチェックすれば、移動したガイドを仕様が指したままになっているのを見つけられます。

1つの要件を、3つのディレクトリすべてで追ってみましょう。実装した側のログがそのケースに触れていなくても、独立したレビュー担当はコードを仕様と照らし合わせられます。

```{.text .ascii-diagram role="img" aria-label="仕様が Passage の A-17 に期待するステータスを決める。ログにはテストの実行が記録される。レビュー担当は同じリビジョンを仕様と照らして確かめる。"}
md_specs/ の仕様  -->  passage / A-17: Shipped
  |
  v
orders.py  -->  test_orders.py  -->  md_protocols/
  |                                  コマンドと結果
  v
同じリビジョンで、仕様と照らした独立の確認
  |
  v
md_reviews/
指摘と再現の手順
```

## プロジェクトを把握するためのマスタープロンプト {#agent-session-warmup}

コーディングエージェントでリポジトリを初めて開くときは、作業を割り当てる前に、エージェントが状況をつかむ時間を取ると役に立ちます。そのために、プロジェクトのルートに**マスタープロンプト**を置いておけます。これは、新しいセッションのたびに、作業コピーをたどる短い読み順を示すものです。たとえばファイル名を `S.MD` とし、「プロジェクトのルートにある `S.MD` を開いて、その読み順に従ってください」とセッションを始めます。別のクライアントでプロジェクトを開くときも、同じファイルを使えます。

注文サービスなら、このファイルは次のようになります。

```markdown
# Getting to know the order service

Start in the directory containing this file. Read the project rules in AGENTS.md and the overview
in README.md if there is one. The aim is to understand the current working copy. Work on your own.
Read files and inspect Git state. Leave edits, test runs, and service calls for a separate assignment.
Skip md_protocols/ and md_reviews/ during this first visit. The assignment will point you to any records you need.

## Reading route

1. Identify the working copy and record the working directory. In a Git repository,
   check the branch, local changes, and HEAD if there are any commits.
   If a manifest pins a component revision, compare it with the checkout.
2. In orders.py, trace the store and order number from the command line to the operator’s reply.
   Find where a record is selected and where the result becomes a message on screen.
3. Read the cases in test_orders.py if the file is already there.
   Identify which revision has a recorded test run and which behavior is still planned.
   If you find no evidence of a run, leave that question open.
4. Locate the standard test command and any project skills. Note where to find the instructions
   when a later assignment calls for them.

Reply in the chat with a short Markdown summary. Which module owns the lookup? What does it receive and return?
Which files and recorded results support your account? Note any discrepancies you found.
```

`AGENTS.md` は常に守るルールを示します。`S.MD` は、エージェントが最初に何を読み、どこまで見れば十分かを伝えます。要約を受け取ったら、修正、調査、レビューをあらためて割り当てられます。中断した作業を再開するときは、[そのタスクのログ](#agent-work-journal)を割り当てに添えます。

## チェックが失敗したときにどこを見るか {#agent-harness-levels}

失敗の場所を突き止めるには、4つの問いを立てます。CI（継続的インテグレーション）とは、プロジェクトが変わったときに自動でチェックを走らせる仕組みです。

| 層 | 答える問い | 注文サービスの例 |
| --- | --- | --- |
| エージェントクライアント | どの操作が使えて、どんなフィードバックがエージェントに届くか？ | 作業ディレクトリでコマンドを実行し、出力、エラー、終了コードを伝え、時間と権限を制限する。 |
| リポジトリ | 新しいセッションでチェックをどう繰り返すか？ | Python のバージョン、コマンド、ステータスがわかっている2つの店舗の注文を記録しておく。 |
| 個々のタスク | やりかけの修正を、誰かがどう再開するか？ | ログにリビジョン、入力 `passage / A-17`、期待する「Shipped」、最後に失敗したチェックを記録する。 |
| 独立した受け入れと CI | まっさらなコピーでも同じ結果になるか？ | 検索の変更について、CI が開発者と同じテストを走らせ、チェックが失敗した理由を記録する。 |

## 指示やスキルを変えて効果はあったか {#agent-workflow-eval}

`AGENTS.md` に「検索を変更したら、同じ番号を2つの店舗で問い合わせる」というルールを足したとします。すると、エージェントは A-17 のバグを1回目で直しました。そのルールが役に立ったのか、ほかのタスクでも残しておくべきかは、どうすればわかるでしょうか？

受け入れ条件がわかっている過去のタスクをいくつか選びます。1つは検索が店舗を取り違えるもの、もう1つは前後に空白のある番号を見落とすもの、3つ目はサービスはすでに動いていて、ヘルプの文面だけを直すものです。それぞれについて、開始時のリビジョン、データ、割り当てを保存しておきます。各結果は独立に確かめます。3つ目のタスクなら、実際のヘルプの文面も確かめます。

各タスクを、古い版と新しい版の `AGENTS.md` で何回かずつ実行します。試行のたびに新しいセッションを開き、開始時のリビジョンのコピーをそれぞれ用意します。モデル、権限、ツール、制限は同じにしておきます。スキルの2つの版も、この方法で比べられます。ルールと一緒にクライアントやモデルも変えたなら、結果は構成全体についてのものになります。ルールだけの効果を見るには、同じクライアントとモデルで比較をやり直します。

比較は Markdown の実行ログとして保存します。たとえば `md_protocols/20261210T140000Z-harness-eval-codex.md` です。タスクごとに、全試行のうち何回が受け入れに通ったか、どれくらいの頻度で手を出す必要があったか、失敗も含めた全試行のコストを記録します。検索の修正が安定した一方で、ヘルプの編集で不要な実行が起きるようになったなら、ルールの言い回しを絞ります。調整に使わなかったタスクで、比較をもう一度行います。[エージェントのワークフローを評価する](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

続いて[検索の自動チェック](#agent-script-parity)に進み、そのあと[エージェントのスクリプトを再利用できるチェックにする](#agent-harness-growth)に進みます。エージェントが外部のサービスを必要とするなら、[オペレーターの権限](#agent-tool-identity)を見てください。
