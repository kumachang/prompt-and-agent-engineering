# 応答が届く前に実行が止まったとき {#agent-recovery}

[作業ログ](#agent-work-journal)でコマンドを見つけ、注文の検索を繰り返しました。今度は別の依頼を考えます。お客さまが荷物の保管期間の延長を希望し、オペレーターはチケットを1件作ることを許可します。エージェントはリクエストを送ったところで接続を失います。ログには送信したことは残っていますが、チケット番号がありません。別のエージェントに「作業を終わらせて」と頼むと、2件目のチケットができてしまうかもしれません。1件目がどうなったかは、どうすればわかるでしょうか？

モデルのコンテキストには、エージェントが今のステップで見たものが入っています。Markdown のログからは、あなたと新しいエージェントが、オペレーターがなぜ延長を求めたのかを知ることができます。結果をサービスに確かめるには、プログラムに**永続的な操作の状態**が必要です。つまり、キー、パラメーター、最後の確認です。キーは送信の前に保存し、再起動後もアクセスできる場所に置いておきます。この例ではデータベースのファイルを使います。作業ディレクトリがプロセスと一緒に消えうるなら、状態はその外に置きます。[冪等性キーの仕組み](#tool-idempotency)

1つ目の演習では、サービスがチケット `T17` を作りました。`X` は失われた応答を表します。検索のときにサービスが作成を確認できなければ、結果はわからないままです。

```{.text .ascii-diagram role="img" aria-label="クライアントは送信前に op-42 を保存する。サービスは T17 を作るが、応答は失われる。再起動後、クライアントは同じキーで検索し、確認された結果を保存する。"}
Client                Service
  |                       |
  | save op-42            |
  |--- create (op-42) --->|
  |                       | T17
  |          X <-- reply -|
  |                       |
  | restart               |
  |--- lookup (op-42) --->|
  |<--------- T17 --------|
  | save T17              |
```

## 2回実行しても、チケットは1件 {#agent-recovery-exercise}

**始める前に。** 新しいディレクトリで `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"` を実行します。バージョン番号が表示されれば、モジュールが使えます。シナリオごとに別のディレクトリを使い、それぞれが自分のジャーナルから始まるようにします。

この発展的な例は、SQLite のテーブルとトランザクションを少し知っていると読みやすくなります。新しい空のディレクトリに `recover_ticket.py` を保存します。SQLite のデータベースの一方はアプリケーションのログを、もう一方は受け取りカウンターのサービスを表します。セッションは注文 `passage / A-17` についてのリクエスト `request-7` を扱い、外部の操作キーとして `op-42` を保存します。実際のシステムでは、リクエストごとに別のキーを使います。

この例では、ID の `request-7`、`op-42`、`T17` を固定しています。どちらのデータベースにも注文のパラメーターは保存していません。`INSERT OR IGNORE` は、一意なキーの重複挿入は防ぎますが、パラメーターが一致しているかどうかは確かめません。サービスでは、パラメーターをキーと一緒に保存し、違うパラメーターでキーが再利用されたら拒否してください。

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("No such operation in the log.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print("Service response lost. Operation", operation, "awaits reconciliation.")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("Creation has not yet been confirmed.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("Service confirmed ticket", receipt[0])
```

1. `python3 recover_ticket.py send` を実行します。スクリプトは2つのトランザクションをどちらもコミットし、応答が失われた箇所で、説明用の終了コード 75 で終わります。このリクエストについて、`session.db` には操作キーと空の結果欄が入っています。チケットはすでに `service.db` にあります。
2. 同じディレクトリで `python3 recover_ticket.py resume` を実行します。新しいプロセスはキーを読み、サービスに結果を問い合わせ、「Service confirmed ticket T17」（サービスがチケット T17 を確認しました）と表示します。`resume` を繰り返します。チケット番号は変わらず、チケットは1件のままです。
3. 新しい空のディレクトリから、同じスクリプトを指定していきなり `resume` を実行します。「No such operation in the log.」（ログにその操作はありません）と表示されるはずです。プログラムが報告するのは、キーを保存してあるリクエストだけです。キーがあってもサービスが結果を確認できないなら、その操作は照合待ちのままにします。
4. 別の空のディレクトリにスクリプトをコピーし、トップレベルの `service = sqlite3.connect("service.db")` の直前に `raise SystemExit(75)` を挿入します。`send` を実行し、挿入した行を消してから `resume` を実行します。「Creation has not yet been confirmed」（作成はまだ確認されていません）と表示され、終了コード 1 で終わるはずです。ログにはもうキーがありますが、サービスにはチケットがありません。キーだけでは成功したとは言えません。

確認が取れたら、`md_protocols/` にある Markdown の復旧ログに「The system of record returned T17 for op-42」（正となるシステムが op-42 に対して T17 を返した）と追記します。これで、オペレーターにチケット番号を伝えられます。あとでお客さまが注文の現在のステータスも知りたがったら、オペレーターの権限で改めて検索してください。チケットを作ってから変わっているかもしれません。

!!! analogy "身近なたとえ"
    支払いの直後に、レジのロール紙が切れました。レジ係の手元には取引番号が残っていて、決済システムには結果があります。次のレジ係はその番号で支払いを確かめ、確認の控えを印刷します。「お客さまが支払いに来た」というメモは状況を説明してくれますが、支払いが成功したことも、もう一度請求しても安全なことも示してはくれません。
