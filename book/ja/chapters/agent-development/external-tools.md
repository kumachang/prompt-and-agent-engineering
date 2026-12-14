# エージェントが外部のサービスを使うとき {#agent-external-tools}

`orders.py` なら、ローカルでコマンドを実行して、どちらの店舗でも確かめられました。ここで、サポートから、エージェントを注文サービスにつないでほしいと頼まれたとします。そのサービスでは、オペレーターは担当する店舗にしかアクセスできません。エージェントに検索ツールを渡す前に、特定のオペレーターに代わって行われた呼び出しが、誰の注文を返しうるのかをはっきりさせます。そのうえで、同じ架空の注文を使って、2つの検索のしかたを比べます。[オペレーターはどの店舗にアクセスできるか？](#agent-tool-identity) · [タスクに合う検索ツールはどれか？](#agent-tool-evals)

## 誰の注文を読めるかをサービスはどう決めるか {#agent-tool-identity}

例を広げます。オペレーターがサインインすると、アプリケーションはアクセス管理サービスから、そのオペレーターに許可された店舗の一覧を受け取ります。Passage のオペレーターが A-17 について尋ねます。エージェントは `find_order(store="passage", number="A-17")` を提案します。もし引数が `depot` になっていたら、そのリクエストは誰の権限で扱われるでしょうか？

```text
operator → application establishes identity and permitted stores
model    → proposes a tool name and arguments
           tool handler checks the store and requested action
           ├─ allowed → call the order service with read access
           └─ denied  → refuse without disclosing the other store’s order
```

設計の1つは、作業環境とサービスのあいだに信頼できる仲介役（ブローカー）を置くものです。仲介役は、認証済みのセッションからユーザーの身元を受け取り、サービスの認証情報を、エージェントが提案したスクリプトを実行するプロセスの外で保管または取得し、必要なサービスへの接続を許可します。受け取る側のサービスは、トークンの宛先（audience）と許可された操作を検証します。MCP で OAuth を使う場合、トークンは受け取るサーバーに結び付けられます。その先の API を呼び出すには、その API で有効な認証情報が必要です。ログに必要なのは、操作 ID とアクセスの判断だけです。[MCP の認可](https://modelcontextprotocol.io/specification/latest/basic/authorization)

**テストデータを使った受け入れチェック。** Passage にしかアクセスできないオペレーターで、3つのリクエストを試します。`passage / A-17` は「Shipped」を返すはずです。`depot / A-17` は、その注文の詳細を何も返さないうちに拒否されるはずです。読み取り専用のアクセスでステータスを変えようとしても拒否され、記録はそのまま残るはずです。これらのチェックで確かめているのは、アカウントとの連携です。手元の `orders.py` では、オペレーターは両方の店舗にアクセスできます。

## 2つの検索ツールを比べる {#agent-tool-evals}

**始める前に。** Python 3 と、元の3件の注文が入った [orders.py](#agent-order-example) を使います。出力の各ペアには、結果と呼び出し回数が入っています。ページはすべてローカルで作られます。

どの行を読んでよいかがはっきりしたら、次はエージェントがその行をどれだけ楽に使えるかを考えます。オペレーターが知りたいのは、1つの番号のステータスです。選んだ店舗から1行ずつ返し、次のページへのポインターを付ける `list_orders` を用意することもできます。注文番号も受け取る `find_order` を用意することもできます。どちらも読み取り専用で、許可された店舗に限られます。このタスクにはどちらのインターフェースがよいでしょうか？

動く `orders.py` の隣に `compare_tools.py` を保存します。このスクリプトは、ツールの応答をローカルで模倣します。ページサイズを1にしているので、3件の記録でもページ分けが目に見えます。スクリプトは、エージェントが一致を見つけるか最後のページに達するまでページを読み進めた場合に、何を受け取るかを示します。

```python
from orders import ORDERS, find_status, number_key


def list_orders(store, offset, page_size=1):
    if page_size < 1:
        raise ValueError("page_size must be positive")
    rows = [(number, status) for shop, number, status in ORDERS if shop == store]
    end = offset + page_size
    page = rows[offset:end]
    next_page = end if end < len(rows) else None
    return page, next_page


def find_order(store, number):
    return find_status(ORDERS, store, number)


def scan(store, number):
    offset = 0
    calls = 0
    while offset is not None:
        page, offset = list_orders(store, offset)
        calls += 1
        for raw_number, status in page:
            if number_key(raw_number) == number_key(number):
                return status, calls
    return None, calls


for shop, number in [("depot", "b-04"), ("passage", "B-04"), ("passage", " a-17 ")]:
    status, calls = scan(shop, number)
    direct = find_order(shop, number)
    print(shop, repr(number), (status, calls), (direct, 1))
```

`python3 compare_tools.py` を実行します。1つ目のタプルは一覧を使ったときの答えと呼び出し回数です。2つ目は、直接検索したときの同じ値です。

| 問い合わせ | 期待する答え | `list_orders` の呼び出し回数 | `find_order` の呼び出し回数 |
| --- | --- | ---: | ---: |
| `depot / b-04` | Being packed | 2 | 1 |
| `passage / B-04` | 注文なし（`None`） | 1 | 1 |
| `passage / ' a-17 '` | Shipped | 1 | 1 |

**何を測ったのでしょうか？** どちらのツールも、3つとも正しく答えます。1つ目のシナリオでは、タスクが別の注文についてのものなのに、一覧には A-17 が表示されます。注文がないことを確かめるには、一覧を最後のページまで読まなければなりません。コピーでページサイズと記録の数を変えてみてください。呼び出し回数と、関係のないデータの量は、別々の向きに変わることがあります。2回目の実行では、`list_orders` の定義で `page_size=2` にします。スライスの境目と次のページは、どちらも `end` を使っています。`depot / b-04` の検索は、一覧の呼び出しが2回から1回になります。

**実際のエージェントで確かめる必要があるのは何か？** このスクリプトが数えているのはツールの呼び出しです。エージェント同士を比べるには、別の実験を行います。

1. モデル、最初のコンテキスト、権限、期待する結果、予算を固定します。一方のグループには一覧のツールだけを、もう一方には直接検索のツールだけを渡します。
2. 同じリクエストを使います。存在しない注文番号や、店舗の指定がなく確認が必要なリクエストも含めます。
3. `md_protocols/20261211T130000Z-order-tools-eval.md` に、正しい結果の割合、呼び出しと再試行の回数、モデルの使用量レポートにある実際の入力トークンと出力トークン、受け入れられる答えまでの時間を記録します。

ツールの説明は、新しいリクエストで試します。どちらの経路でも、与えられた権限の範囲で正しい答えを出せるなら、どちらも許容できます。[ツール評価の例](https://www.anthropic.com/research/writing-tools-for-agents)

!!! analogy "身近なたとえ"
    クロークでは、預かり品の一覧を1ページずつ読むこともできますし、この引換券のコートはどのフックにあるかと尋ねることもできます。コートを1着見つけるなら、引換券が便利です。全部の在庫を数えるなら、一覧が必要です。どちらの方法がよいかは、来た人の用件がわかって初めて比べられます。
