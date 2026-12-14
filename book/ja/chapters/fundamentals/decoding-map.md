# デコーディングのパラメーターのマップ {#vi-params}

このマップはリファレンスとして使ってください。最初に読むときは、[デコーディングの解説](#llamacpp)から始めます。フィルターを一通り知ったら、ここに戻って用語を探したり、[llama.cpp での実行順](#12-sampler-chain)を確かめたりしてください。

**パラメーターのグループ。** 下のブロックは、設定を目的ごとにまとめたものです。マップ上の位置は実行順を表しているわけではありません。ロジットバイアス（`logit_bias`）は、指定したトークン ID のロジットにオフセットを足します。DRY ペナルティは、繰り返されているトークン列の長さによって決まります。文法は無効な続きを除外するので、貪欲デコーディングは許された中で最もスコアの高いトークンを選びます。

!!! map-legend ""
    - **ロジットの変換**{.logit-mod}
    - **構造の制約**{.struct}
    - **分布**{.dist}
    - **候補の絞り込み**{.filter}
    - **繰り返しへのペナルティ**{.penalty}
    - **制御**{.ctrl}

!!! decoding-stage "生のスコア"
    - [`logits` ロジット（スコアのベクトル）](#logits){.logit-mod}

!!! decoding-stage "バイアスとペナルティ"
    - [`mod` Logit Bias](#71-logit-bias){.logit-mod}
    - [`pen` Repeat Penalty](#51-repeat-penalty){.penalty}
    - [`pen` Presence Penalty](#53-presence-penalty){.penalty}
    - [`pen` Frequency Penalty](#54-frequency-penalty){.penalty}

!!! decoding-stage "有効性のチェック"
    - [`gram` GBNF 文法](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "確率"
    - [`prob` ソフトマックス（ロジット → P）](#softmax){.dist}

!!! decoding-stage "ペナルティの後に続く通常のチェーンの段階"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` 温度](#21-temperature){.dist}

!!! decoding-stage "トークンの選択"
    - [`ctrl` 貪欲（argmax）](#greedy){.ctrl}
    - [`ctrl` シード](#seed){.ctrl}
    - [`alt` Mirostat（別の分岐）](#72-mirostat){.ctrl}

!!! decoding-stage "停止"
    - [`stop` EOS トークン](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` 停止シーケンス](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

文法は、選ばれたトークンが許されているかを確かめ、必要ならサンプリングのやり直しに加わります。確率を必要とする段階ではソフトマックスを使います。[順番で結果が変わる例](#12-sampler-chain)

### パラメーターどうしの関係 {#decoding-interactions}

この表は、通常の共通サンプラーと、それとは別の Mirostat の分岐を表しています。色は、組み合わせられる構造の制約と、順番や絞り込みの積み重なりに注意が要る組み合わせを示します。別の分岐である [Mirostat v2](#mirostat-v1-vs-v2) は温度の後に動きます。サプライザル（意外さ）のしきい値でトークンを絞り込み、選ぶたびにしきい値を更新します。

|  | [温度](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [文法](#4-grammar-gbnf){.term-link} | [Rep.Pen](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[温度](#21-temperature){.term-link}** | — {.rel-cell-neutral} | T > 0 なら順位は保たれる {.rel-cell-neutral} | 順番で結果が変わる {.rel-cell-conflict} | 順番で結果が変わる {.rel-cell-conflict} | T = 0 でよい {.rel-cell-synergy} | ペナルティでスコアが変わる {.rel-cell-neutral} | T の後に Mirostat {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | T > 0 なら順位は保たれる {.rel-cell-neutral} | — {.rel-cell-neutral} | 2重の足切り {.rel-cell-conflict} | 2重の足切り {.rel-cell-conflict} | k = 1 でよい {.rel-cell-synergy} | ペナルティで首位が変わりうる {.rel-cell-neutral} | Top-K は使われない {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | 順番で結果が変わる {.rel-cell-conflict} | 2重の足切り {.rel-cell-conflict} | — {.rel-cell-neutral} | 2重の足切り {.rel-cell-conflict} | 両立する {.rel-cell-synergy} | 確率の合計が変わる {.rel-cell-neutral} | Top-P は使われない {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | 順番で結果が変わる {.rel-cell-conflict} | 2重の足切り {.rel-cell-conflict} | 2重の足切り {.rel-cell-conflict} | — {.rel-cell-neutral} | 両立する {.rel-cell-synergy} | 足切りが変わる {.rel-cell-neutral} | Min-P は使われない {.rel-cell-neutral} |
| **[文法](#4-grammar-gbnf){.term-link}** | T = 0 でよい {.rel-cell-synergy} | k = 1 でよい {.rel-cell-synergy} | 両立する {.rel-cell-synergy} | 両立する {.rel-cell-synergy} | — {.rel-cell-neutral} | 有効な候補から選ぶ {.rel-cell-neutral} | 両立する {.rel-cell-synergy} |
| **[Repeat Penalty](#51-repeat-penalty){.term-link}** | ペナルティでスコアが変わる {.rel-cell-neutral} | ペナルティで首位が変わりうる {.rel-cell-neutral} | 確率の合計が変わる {.rel-cell-neutral} | 足切りが変わる {.rel-cell-neutral} | 有効な候補から選ぶ {.rel-cell-neutral} | — {.rel-cell-neutral} | ペナルティは使われない {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | T の後に Mirostat {.rel-cell-neutral} | Top-K は使われない {.rel-cell-neutral} | Top-P は使われない {.rel-cell-neutral} | Min-P は使われない {.rel-cell-neutral} | 両立する {.rel-cell-synergy} | ペナルティは使われない {.rel-cell-neutral} | — {.rel-cell-neutral} |

たとえば、Top-K の前にペナルティをかけると、k = 1 でも首位が入れ替わることがあります。文法があれば、貪欲デコーディングは有効な続きを選びます。[GBNF の例](#11-temperature00-top_k1-grammar)

---
