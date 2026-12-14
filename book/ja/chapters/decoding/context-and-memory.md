# 8. Context and memory {#8}

## 8.1 Context size {#81}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `n_ctx` | int | Context window size in tokens |

The `--ctx-size` launch option sets the working context in llama.cpp. At 0, the common CLI takes the size from the model. On a server, also check the effective context for one sequence. When the window fills, a request may be rejected, generation may stop, or the window may shift if supported and enabled. Reserve space for new tokens in advance.

## 8.2 RoPE scaling for longer contexts {#82-rope-scaling}

| Parameter | Type | Purpose |
| --- | --- | --- |
| `rope_freq_base` | float | Base [RoPE](#7-positional-encoding){.term-link} frequency |
| `rope_freq_scale` | float | Frequency scaling factor |

RoPE scaling changes how positions are represented. Some models train with a particular scheme. Extrapolation beyond training length is also possible without further training. A larger available window alone does not establish quality. Test retrieval of a specific fact from the beginning, middle, and end of a long input.

!!! analogy "Everyday analogy"
    A smaller map scale can fit an entire route onto a page. Check whether you can still see the turns you need. Capacity and the ability to distinguish details are separate measurements.

---
