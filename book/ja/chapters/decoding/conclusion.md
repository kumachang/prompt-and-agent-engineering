# 14. Engineering takeaways {#14}

1. For machine-readable output, define a [schema or grammar](#42-json-schema), inspect the stop reason, and parse the object.
2. To evaluate the value selected, start with a baseline and compare labels with reference answers. Greedy decoding works with or without a structural constraint.
3. When tuning filters, consider [stage order](#12-sampler-chain). Temperature before top-P and temperature after top-P can yield different candidate sets.
4. Record the model version, runtime, and full request. With random sampling, repeat comparisons using the same sets of seeds.

In [Part 3](#llm) we keep decoding settings fixed and reorder the prompt blocks. Will the selected label change? See [Appendix A](#appendix-a) for individual parameters.
