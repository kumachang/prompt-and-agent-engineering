# Decoding parameter map {#vi-params}

Use this map as a reference. On a first reading, start with the [decoding walkthrough](#llamacpp). Once you know the filters, return here to find a term or check the [execution order in llama.cpp](#12-sampler-chain).

**Parameter groups.** The blocks below group settings by purpose. Their position on the map does not prescribe an execution order. Logit Bias (`logit_bias`) adds an offset to the logit of the specified token ID. The DRY penalty depends on the length of a repeated token sequence. A grammar rules out invalid continuations, so greedy decoding picks the highest-scoring allowed token.

!!! map-legend ""
    - **Logit transformations**{.logit-mod}
    - **Structural constraint**{.struct}
    - **Distribution**{.dist}
    - **Candidate filtering**{.filter}
    - **Repetition penalties**{.penalty}
    - **Control**{.ctrl}

!!! decoding-stage "Raw scores"
    - [`logits` Logits (score vector)](#logits){.logit-mod}

!!! decoding-stage "Biases and penalties"
    - [`mod` Logit Bias](#71-logit-bias){.logit-mod}
    - [`pen` Repeat Penalty](#51-repeat-penalty){.penalty}
    - [`pen` Presence Penalty](#53-presence-penalty){.penalty}
    - [`pen` Frequency Penalty](#54-frequency-penalty){.penalty}

!!! decoding-stage "Validity check"
    - [`gram` GBNF Grammar](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "Probabilities"
    - [`prob` Softmax (logits → P)](#softmax){.dist}

!!! decoding-stage "Ordinary chain stages after penalties"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` Temperature](#21-temperature){.dist}

!!! decoding-stage "Token selection"
    - [`ctrl` Greedy (argmax)](#greedy){.ctrl}
    - [`ctrl` Seed](#seed){.ctrl}
    - [`alt` Mirostat (alternative branch)](#72-mirostat){.ctrl}

!!! decoding-stage "Stopping"
    - [`stop` EOS Token](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` Stop sequences](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

The grammar checks whether the selected token is allowed and participates in resampling if necessary. Stages that need probabilities use softmax. [An example where order matters](#12-sampler-chain)

### How the parameters interact {#decoding-interactions}

The table describes the ordinary common sampler and its separate Mirostat branch. Color highlights compatible structural constraints and combinations where order or cumulative filtering deserves attention. In a separate branch, [Mirostat v2](#mirostat-v1-vs-v2) runs after temperature. It filters tokens by a surprisal threshold and updates the threshold after each choice.

|  | [Temp](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [Grammar](#4-grammar-gbnf){.term-link} | [Rep.Pen](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Temperature](#21-temperature){.term-link}** | — {.rel-cell-neutral} | Rank preserved at T > 0 {.rel-cell-neutral} | Order matters {.rel-cell-conflict} | Order matters {.rel-cell-conflict} | T = 0 is valid {.rel-cell-synergy} | Penalty changes scores {.rel-cell-neutral} | T before Mirostat {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | Rank preserved at T > 0 {.rel-cell-neutral} | — {.rel-cell-neutral} | Two cutoffs {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | k = 1 is valid {.rel-cell-synergy} | Penalty can change the leader {.rel-cell-neutral} | Top-K bypassed {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | Order matters {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | — {.rel-cell-neutral} | Two cutoffs {.rel-cell-conflict} | Compatible {.rel-cell-synergy} | Mass changes {.rel-cell-neutral} | Top-P bypassed {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | Order matters {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | Two cutoffs {.rel-cell-conflict} | — {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | Cutoff changes {.rel-cell-neutral} | Min-P bypassed {.rel-cell-neutral} |
| **[Grammar](#4-grammar-gbnf){.term-link}** | T = 0 is valid {.rel-cell-synergy} | k = 1 is valid {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | — {.rel-cell-neutral} | Select from valid candidates {.rel-cell-neutral} | Compatible {.rel-cell-synergy} |
| **[Repeat Penalty](#51-repeat-penalty){.term-link}** | Penalty changes scores {.rel-cell-neutral} | Penalty can change the leader {.rel-cell-neutral} | Mass changes {.rel-cell-neutral} | Cutoff changes {.rel-cell-neutral} | Select from valid candidates {.rel-cell-neutral} | — {.rel-cell-neutral} | Penalties bypassed {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | T before Mirostat {.rel-cell-neutral} | Top-K bypassed {.rel-cell-neutral} | Top-P bypassed {.rel-cell-neutral} | Min-P bypassed {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | Penalties bypassed {.rel-cell-neutral} | — {.rel-cell-neutral} |

For example, a penalty applied before top-K can change the leader even at k = 1. With a grammar, greedy decoding picks a valid continuation. [GBNF example](#11-temperature00-top_k1-grammar)

---
