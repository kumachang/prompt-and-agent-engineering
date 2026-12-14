# 手での確認をテストにする {#agent-script-workshop}

**始める前に。** ターミナルで、動く `orders.py` のあるディレクトリに移動します。`unittest` は Python 3 に含まれています。`sh` が必要なのは[既存スクリプトとの比較](#agent-script-inventory)のときだけです。

あなたは両方の店舗で A-17 を確かめました。次の編集のあと、あなたか、新しいセッションのエージェントが、同じコマンドと期待するステータスを必要とします。その両方を、プロジェクトのルートから実行できるチェックにしましょう。

## 4つのケースを1つのファイルに {#agent-script-parity}

次の `test_orders.py` を、動く [orders.py](#agent-order-example) と同じ場所に保存し、そのディレクトリで `python3 -m unittest -v test_orders` を実行します。どのテストも、オペレーターが実際に使うコマンドを実行します。4つとも `check_lookup` で結果を確かめ、店舗・番号・期待する結果はそれぞれが渡します。注文が見つからないとき `orders.py` が終了コード 1 を返すのは想定どおりです。そのコードを返して「Order not found」と表示すれば、テストは通ります。

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "Ready for pickup", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "Shipped", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "Being packed", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "Order not found", 1)
```

動く版では4つのテストがすべて通ります。元のバグがあると2つが失敗します。Passage の A-17 にもう一方の店舗のステータスが返り、B-04 が選んだ店舗の外で見つかってしまうからです。次の章では、[これらのチェックをプロジェクトの作業環境に組み込みます](#agent-harness-growth)。

!!! analogy "身近なたとえ"
    ホテルの錠前を交換したら、カードキーを2枚試します。泊まっているお客さまのカードでは扉が開き、隣の部屋のお客さまのカードでは閉まったままでなければなりません。1枚目しか試さなければ、誰のカードでも開く錠前を見逃します。検索のテストでも、B-04 は Depot では見つかり、Passage では「Order not found」にならなければなりません。

## プロジェクトに使い捨てのスクリプトがすでにあるとき {#agent-script-inventory}

この例では POSIX の `sh` シェルを使います。この1か月で、サポートが Depot と Passage 用に別々のチェックを書いていたとします。上の最初の2つのテストと比べてみましょう。

作業ディレクトリにある2つのスクリプトです。`orders.py` と同じ場所に保存します。1つ目の `check-depot.sh` は、小文字で前後に空白を付けて入力した番号を確かめます。

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Ready for pickup" ]
```

2つ目の `check-passage.sh` は、もう一方の店舗を確かめます。

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Shipped" ]
```

`sh check-depot.sh` を実行し、すぐに `echo $?` で確かめます。`check-passage.sh` でも同じことをします。動く版では、どちらのチェックも何も表示せず、終了コード 0 で終わります。検索が注文番号しか比べていない場合、Depot のチェックは通ったままですが、Passage のチェックは 1 を返します。

古いスクリプトは、同じコマンドを別のデータで試しています。`test_orders.py` では、共通の呼び出しを `check_lookup` にまとめています。2つのテストが元の期待値をそのまま残し、さらに2つが、保存データの空白と、選んだ店舗で見つからない場合を確かめます。

**余分な空白を確かめる。** `sh` の `$(...)` による置き換えは、末尾の改行を取り除き、空白は残します。この出力については、Python の `rstrip("\n")` も同じ動きをします。`orders.py` のコピーで `print(status)` を `print("  " + status + "  ")` に置き換えてみてください。Depot のスクリプトは 1 で終わり、まとめたテストではステータスのチェックが3つ失敗します。`strip()` を使っていたら、この欠陥は見つからなかったでしょう。次に進む前に、動く版に戻しておきます。

スクリプトを置き換える前に、既知の欠陥を入れた版も含め、古いチェックと新しいチェックを同じデータで走らせます。古いスクリプトが実際のサービスを相手にしていたなら、その結合チェックも残しておきます。結果を比べ終えてから、CI やほかの呼び出し元を共通のコマンドに切り替えます。
