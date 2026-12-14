# 5. 繰り返しを抑える {#5}

3つのペナルティは、指定したウィンドウの中のトークンの履歴を使います。最大値を選ぶ前に順位が変われば、貪欲デコーディングにも影響します。

## 5.1 Repeat Penalty {#51-repeat-penalty}

**始める前に。** 下のコードは計算の一部です。Python 3 で実行するには、前に `token, recent_tokens, logit, penalty = 7, [7, 9], -3, 1.2` を、後ろに `print(logit)` を置きます。そのあとリストの 7 を 8 に変えて、ペナルティがまだかかるかを見てください。

| パラメーター | 型 | 中立の既定値 |
| --- | --- | --- |
| `repeat_penalty` | float | 1.0 |

履歴のウィンドウにあるトークンについて、正のロジットはペナルティで割り、負のロジットはペナルティを掛けます。係数が1より大きければ、どちらの場合もスコアは下がります。

```python
if token in recent_tokens:
    logit = logit / penalty if logit > 0 else logit * penalty
```

たとえば係数が 1.2 なら、ロジット 3 は 2.5 に、−3 は −3.6 になります。ほかの候補のロジットが 2.8 なら、top_k = 1 でもペナルティによって勝者が入れ替わります。[ペナルティの実装](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp)

| repeat_penalty (p) | 効果 |
| --- | --- |
| 1.0 | 無効 |
| 1.0 &lt; p ≤ 1.1 | 繰り返しを軽く抑える |
| 1.1 &lt; p ≤ 1.3 | よく調整に使われる範囲 |
| p &gt; 1.3 | 強く抑え、出力が崩れることがある |

> 構造化出力では、`repeat_penalty = 1.0` から始めてください。ペナルティはトークン ID にかかります。JSON の中で、単独のコロンと引用符につながったコロンは別の ID になることがあります。大きなペナルティをかけると、必須のキーが再び出てきにくくなることがあります。

---

## 5.2 Repeat Last N {#52-repeat-last-n}

| パラメーター | 型 | 既定値 |
| --- | --- | --- |
| `repeat_last_n` | int | 64 |

繰り返しペナルティをかける履歴のウィンドウを、トークン数で指定します。

`repeat_last_n = 64` なら、履歴には直近の最大64トークンが入ります。1つの単語がウィンドウの中で複数の位置を占めることもあります。

| repeat_last_n | 効果 |
| --- | --- |
| 0 | 無効 |
| 64 | 標準的なウィンドウ |
| 256+ | 広いウィンドウ。離れた位置の繰り返しも捉える |
| −1 | 作業用のコンテキストサイズを使う |

---

## 5.3 Presence Penalty {#53-presence-penalty}

| パラメーター | 型 | 値の例 |
| --- | --- | --- |
| `presence_penalty` | float | −0.5, 0, 0.5 |

トークンがウィンドウに現れていれば、係数をロジットから**1回だけ**引きます。正の値はスコアを下げ、負の値は上げ、0 なら効果はありません。[リビジョン `7de1119` の llama.cpp CLI](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/arg.cpp#L2096-L2115) は、両方の係数が有限の値かどうかを確かめます。API によっては独自の制限があります。

```
logit[token] -= presence_penalty   (if the token appeared at least once)
```

---

## 5.4 Frequency Penalty {#54-frequency-penalty}

| パラメーター | 型 | 値の例 |
| --- | --- | --- |
| `frequency_penalty` | float | −0.5, 0, 0.5 |

差し引く量は、ウィンドウの中での**出現回数に比例**します。あるトークンが3回現れていて、ロジットが 4 だとします。係数 0.5 なら `4 − 3 × 0.5 = 2.5` です。係数 −0.5 なら `4 − 3 × (−0.5) = 5.5` となり、繰り返しを促します。

```
logit[token] -= frequency_penalty * count(token)
```

!!! analogy "身近なたとえ"
    コピー店では、1ページのコピーが1枚2セントです。1枚なら代金に2セント、3枚なら6セントが加わります。正の frequency penalty も同じように、トークンが1回現れるごとに同じ量を差し引きます。presence penalty は、ページの種類ごとに最初の1枚にだけかかる一回きりの料金のようなものです。

### repeat、presence、frequency の各ペナルティの比較 {#repeat-presence-frequency-penalty}

| 性質 | [repeat_penalty](#51-repeat-penalty){.term-link} | [presence_penalty](#53-presence-penalty){.term-link} | frequency_penalty |
| --- | --- | --- | --- |
| 方法 | ロジットの符号に応じて倍率をかける | ロジットから引く | ペナルティ × 出現回数を引く |
| 一度現れたあと、回数に依存するか | しない | しない | する |
| 繰り返しを抑えるときのたとえ | 前に注文した料理の魅力を下げる | 「注文済み」の印を付ける | その料理を前に注文した回数ごとに料金を足す |

中立の設定から始めて、係数は一度に1つずつ変えてください。複数のペナルティを有効にすると、その効果は処理の順番に従って組み合わさります。

---
