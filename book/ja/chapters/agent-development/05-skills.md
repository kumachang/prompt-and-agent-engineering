# 確認手順をスキルにするとき {#agent-skills}

一度きりの確認なら、コマンドで十分です。同じ手順がタスクをまたいで何度も出てくるなら、その手順を**スキル**としてまとめます。いつ使うのか、どんな結果を出すのかを書いておくものです。手元にはすでに[5つの自動化された検索テスト](#agent-regression-suite)があります。

## SKILL.md に何を書くか {#agent-skill-authoring}

**始める前に。** まず `python3 -m unittest -v test_orders` で[5つのテスト](#agent-regression-suite)を実行します。手順は手で追ってもかまいません。自動で見つけてもらえるかを確かめるには、スキルに対応したクライアントを使います。

`check-orders` というスキルを考えます。Agent Skills の形式では、スキルはディレクトリ1つ、`SKILL.md` ファイル1つ、少しのメタデータでできています。`name` の値はディレクトリ名と一致させます。エージェントクライアントは `description` を見て、そのスキルがどのタスクに合うかを判断します。例、参考資料、スクリプトを同じ場所に置くこともできます。次のファイルを、本編の演習の `orders.py` と `test_orders.py` と一緒に試してみてください。

```markdown
---
name: check-orders
description: Checks order lookup after changes to store filtering, number comparison, or handling of missing orders.
---

1. In the directory containing orders.py and test_orders.py, run python3 -m unittest -v test_orders.
2. Run these three commands even if all tests passed.
   python3 orders.py --store depot --number A-17
   python3 orders.py --store passage --number A-17
   python3 orders.py --store passage --number B-04
3. Record the test count and result in the Markdown session log in md_protocols/.
   Record each command’s output and exit code. Compare them in order with the expected results
   “Ready for pickup” (0), “Shipped” (0), “Order not found” (1).
   Mark the check as failed if any output or exit code differs.
   If a different test failed, repeat the command using that test’s inputs as well.
```

「変更のあとは両方の店舗を確かめる」というルールは、プロジェクト全体に当てはまります。`check-orders` スキルは、いつコマンドを実行するか、どの順番で実行するか、結果をどう確かめるかを定めます。コマンドを実行するのはツールです。ここではローカルの Python で足ります。外部のツールが必要なら、MCP でクライアントにつなげられます。[MCP の仕組み](#60-mcp) · [Agent Skills の仕様](https://agentskills.io/specification)

```{.text .ascii-diagram role="img" aria-label="作業環境の中では、プロジェクトのルールとスキルの指示が、行動の選択を導く。行動の手段は、ローカルのコマンドと MCP でつないだツールの2つ。"}
エージェントの作業環境（ハーネス）

+-- AGENTS.md
|   どのタスクにも当てはまるプロジェクトのルール
|
+-- SKILL.md
|   検索を確かめる手順
|
v
ツールを選ぶ
|
+--> ローカルのコマンド
|    python3 -m unittest
|
+--> 外部のツール
     必要なら MCP 経由
```

## Claude Code でスキルを使う {#agent-skill-discovery}

ローカルの **Claude Code** セッションで `check-orders` を試すには、ファイルを `.claude/skills/check-orders/SKILL.md` に置き、クライアントでプロジェクトを開きます。検索を変更したあと、`/check-orders` でスキルを呼び出します。エージェントが自分でスキルを選ぶときには、説明文（description）が判断の材料になります。明日、別のクライアントで作業を再開したら、`/check-orders` がなかったとします。そのタスクでは、`SKILL.md` のパスをエージェントに渡して、その手順に従うよう頼みます。今後も使うつもりなら、そのクライアントがプロジェクトのスキルをどこから見つけるのかを調べておきます。[Claude Code のスキル](https://code.claude.com/docs/en/skills)

段階的な読み込み（progressive loading）では、クライアントは最初に、名前と短い説明の一覧だけを見せます。スキルが選ばれると、本体の指示を渡します。補助のファイルはエージェントが必要に応じて読むので、何十もある長い手順が、タスクのたびにコンテキストウィンドウを埋めることはありません。実際に実行できるかどうかは、使えるツール、権限、インストールされた環境で決まります。テストデータが手に入らないなら、どのケースがまだ確かめられていないかを明記します。[演習のテスト](#agent-regression-suite) · [クライアントにスキル対応を追加する](https://agentskills.io/client-implementation/adding-skills-support)

```text
available skill descriptions → does the task match?
                              ├─ yes → open SKILL.md → read the resource you need → verify the result
                              └─ no  → handle the task normally
```

| スキルを試すための依頼 | 期待する動き |
| --- | --- |
| 「検索を変更したので、同じ番号を2つの店舗で確かめてください」 | 手順に従い、両店舗のステータスと、見つからない注文に対する結果を報告する。 |
| 「カンマを1つ直しました。何が変わったか見せてください」 | 変更を見せる。注文のチェック一式を実行するのは、頼まれたときか、プロジェクトのルールで必要なときだけ。 |
| 「『Ready for pickup』はどういう意味ですか？」 | ステータスを説明する。この依頼は検索の変更もテストも求めていない。 |

## スキルを更新する前に確かめること {#agent-skill-provenance}

`check-orders` の作者が、コマンドを `SKILL.md` から `scripts/check_orders.py` に移したとします。メニューに出る名前は変わりません。新しいコードが動くのは、スクリプトを呼び出すコマンドをクライアントが許可して実行したときだけです。

1. インストールされているコピーがどのリポジトリから来たのか、レビューしたのはどのリビジョンなのかを特定します。スクリプトと依存関係も含めて、スキルのディレクトリ全体を提案されたリビジョンと比べます。リビジョンを固定しておけば、その選択を再現できます。ハッシュを比べるときは、信頼できる出どころの値と比べます。
2. 変わったコマンドを読みます。単純な検索が急にネットワークのライブラリ、本番の認証情報、注文を編集する権限を必要とするようになったら、合意したどのタスクがそのアクセスを必要とするのかを突き止めます。新しいパッケージの出どころと、そのパッケージが何をインストールするかを確かめます。名前がモデルの提案と一致している、というだけでは足りません。
3. 本番の認証情報を使わずに、演習ディレクトリの架空の注文で更新を試します。リビジョンと2つの店舗の応答を、`md_protocols/` にあるスキル更新用の Markdown のログに記録します。MCP サーバーについても同じように、出どころ、バージョン、実際の起動コマンドを確かめます。[権限はどこで確かめられるか](#agent-tool-identity) · [Agent Skills のディレクトリの中身](https://agentskills.io/specification)

## Codex の指示ファイルのリファレンス {#agent-instruction-discovery}

**S に注意。** Codex は既定で `AGENTS.md` を探します。既存の `AGENT.md` という名前に対応させるには、`project_doc_fallback_filenames = ["AGENT.md"]` を設定します。同じディレクトリでは、フォールバックの名前より標準の名前が優先されます。ほかのクライアントについては、見つけ方のルールを別に確かめてください。[Codex のプロジェクト指示](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

Git のプロジェクトでは、Codex はまず Codex ディレクトリ（ふつうは `~/.codex`）にある個人の指示から始め、続いてプロジェクトのルートから作業ディレクトリまでのファイルを順に読みます。作業ディレクトリに近いファイルの指示ほど、一般的な指示を細かく補います。1つのディレクトリから読むファイルは多くても1つで、`AGENTS.override.md` が `AGENTS.md` より優先されます。

大きなプロジェクトでは、インポートに固有のルールを `services/import/AGENTS.md` に置くかもしれません。ルートから始めたセッションでは、その入れ子のファイルが、起動時に読み込まれるファイルに自動で加わるわけではありません。`services/import` で新しいセッションを始め、読み込んだ指示とテストのコマンドを一覧にしてもらってください。[指示ファイルを探す順番](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
