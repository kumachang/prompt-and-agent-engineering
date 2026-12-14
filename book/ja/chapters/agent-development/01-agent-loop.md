# 第4部 エージェントを使ったソフトウェア開発 {#agent-development}

**第4部の作業場所。** 空のディレクトリを1つ作ります。必要なのはエディター、ターミナル、標準ライブラリ付きの Python 3 です。`python3 --version` で確かめてください。Python の関数が読めて、ファイルのあるディレクトリからコマンドを実行できれば十分です。まず [orders.py](#agent-order-example) を保存し、そのあと[テスト](#agent-script-parity)を足します。注文の検索は手で確かめることもできます。

あなたは、同じ小売チェーンに属する2つの店舗 Depot と Passage の注文検索を保守しています。Passage のオペレーターからチケットが届きました。「A-17 を検索したら、画面には『Ready for pickup（受け取り可能）』と出ました。でもお客さまには発送通知が届いています」。サポートが記録を確認したところ、Passage の A-17 は発送済みでした。Depot には**同じ番号の別の注文**があり、そちらは受け取り可能です。手元にあるのは苦情と、正しいとわかっている2つの結果です。まず何を確かめますか？

自分のプロジェクトで使うなら、[エージェントの作業環境](#agent-harness)と[ディレクトリ構成](#agent-project-records)から始めてください。最初の変更のあとは、[次に進むかどうか](#agent-entropy-routine)を判断します。今のやり方を見直すには[チェックリスト](#agent-practice-checklist)を使います。

## リポジトリでエージェントはどう動くか {#agent-loop}

修正を任せるには、演習用のフォルダを [Claude Code](https://code.claude.com/docs/en/overview)、[OpenCode](https://opencode.ai/docs/) などのエージェントクライアントで開きます。そのフォルダでの作業と、ローカルでの Python の実行を許可してください。3件の架空の注文に対する検索はオフラインで動き、店舗の認証情報も本番データベースも要りません。掲載したコードは Python 3.12 で確かめています。

目標を決め、どんな結果なら受け入れるかを決めるのは開発者です。モデルは、検索関数の場所を探すといった次の一手を提案します。クライアントは権限を確かめ、許可されたコマンドを実行して、その出力をモデルに返します。モデルはその出力をもとに、別の確認を提案するか、開発者に質問するか、結果を報告します。[モデルがツールを呼び出す仕組み](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="モデルが次の一手を選ぶ。クライアントは許可されたコマンドを実行し、出力をモデルに返す。質問と結果は開発者に届く。"}
     目標と受け入れ条件
       |
       v
+--> モデルが次の一手を選ぶ
|      |
|      +--> 開発者への質問、または報告
|      |
|      v
|    クライアントが権限を確かめる
|      |
|      +--> 許可されたコマンド
|                |
|                v
+-------------- 出力
```

## 最初の確認を自分でやってみる {#agent-first-observation}

### 注文データと動く orders.py {#agent-order-example}

<span id="agent-index-example"></span>

まずは**動く版**から始めて、正しい結果がどう見えるかを知っておきます。そのコピーの1行を変えて、オペレーターの苦情を再現します。`depot` と `passage` は、オペレーターが扱える2つの店舗を表します。3件目の注文に注目してください。レジが番号の前後に空白を付けたまま保存しています。

| 店舗 | 保存されている番号 | ステータス |
| --- | --- | --- |
| `depot`（Depot） | `A-17` | Ready for pickup（受け取り可能） |
| `passage`（Passage） | `A-17` | Shipped（発送済み） |
| `depot`（Depot） | `" B-04 "` | Being packed（梱包中） |

動く例を `orders.py` として保存します。コマンドは店舗と注文番号を `find_status` に渡します。この関数は行を順に調べ、最初に一致した記録のステータスを返します。一致すればステータスを表示して終了コード 0 で終わり、見つからなければ「Order not found」と表示して終了コード 1 で終わります。

```python
import argparse

ORDERS = [
    ("depot", "A-17", "Ready for pickup"),
    ("passage", "A-17", "Shipped"),
    ("depot", " B-04 ", "Being packed"),
]


def number_key(text):
    return text.strip().casefold()


def find_status(orders, store, number):
    key = number_key(number)
    for order_store, order_number, status in orders:
        if order_store == store and number_key(order_number) == key:
            return status
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--store", required=True)
    parser.add_argument("--number", required=True)
    args = parser.parse_args()
    status = find_status(ORDERS, args.store, args.number)
    if status is None:
        print("Order not found")
        return 1
    print(status)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### バグを見つけ、修正を確かめる {#agent-first-run}

作業用にコピーした `orders.py` で、検索条件から `order_store == store and` だけを消します。そのうえで、オペレーターの依頼をエージェントに渡します。

> Passage の注文 A-17 は発送済みなのに、検索すると「Ready for pickup」と出ます。問題を再現して検索を直してください。修正の前と後で、両方の店舗について実行したコマンドと実際の結果を Markdown のログ `md_protocols/20261210T101500Z-order-status-claude.md` に残してください。元の注文データは変えないでください。

変更の前と後に、次のコマンドを実行します。エージェントとは別に、自分で実行してもかまいません。

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

修正前は、どちらの問い合わせでも番号が1行目に一致します。2つのコマンドはどちらも「Ready for pickup」と表示し、終了コード 0 で終わります。

修正では、同じ記録の中で店舗と番号の両方が一致する必要があります。変更を上の動く版と見比べてください。Depot は引き続き「Ready for pickup」、Passage は「Shipped」と表示されるはずです。両方のコマンドをもう一度実行し、エージェントの結果を表と照らし合わせます。Bash では `echo $?` で直前のコマンドの終了コードが見られます。

## エージェントが修正を重ねてもバグが残るとき {#agent-debug-hypotheses}

このサービスに Web のフォームができたとします。コマンドラインでは Passage の A-17 は「Shipped」と出るのに、オペレーターの画面にはまだ「Ready for pickup」と表示されます。エージェントは `find_status` をもう一度書き直そうと提案してきます。もっともらしい説明はすでに2つあります。フォームが間違った店舗コードを送っているのか、古い結果を表示しているのか。検索をもう一度直しても、どちらが起きたのかはわかりません。

> 修正をいったん止めてください。テスト用のフォームで Passage を選び、A-17 を入力します。その同じリクエストについて、フォームが送った店舗コード、API が返したステータス、画面に表示されたステータスを、`md_protocols/` の Markdown の作業ログに記録してください。

リクエストに `passage` が入っていて、レスポンスが「Shipped」だったとします。それでもフォームに「Ready for pickup」と出るなら、フォームがそのレスポンスをどう扱っているかをエージェントに追ってもらいます。リクエストの時点で `depot` が入っているなら、選んだ店舗がどうやってリクエストに入るのかを先に確かめます。エージェントがターミナルしか使えない場合は、テスト用のブラウザーでリクエストとレスポンスを自分で取得してもかまいません。リクエストとレスポンスを確かめるまでは、原因はわかっていません。修正後は、オペレーターと同じ手順をフォームでもう一度たどります。

今回は、オペレーターに何が表示されるべきかをサポートがすでに知っていました。では、選んだ店舗で注文が見つからず、画面に何を出すかを誰も決めていないときは、どこから始めればよいでしょうか？[進め方を選ぶ](#agent-methods)
