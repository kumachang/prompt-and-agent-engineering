# A pre-release prompt checklist {#14-}

<span id="15"></span>Decide which features the model extracts and which decisions can be implemented in code. Then compare the old and new prompts on the same records.

- Have you defined the expected labels for approval, rejection, and an unknown feature?
- After applying the chat template and length limit, can the model see both the rule and the record?
- When testing order, did you keep the block text, separators, message roles, and response format fixed?
- Did you record the model and runtime versions, decoding settings, and seeds used for random sampling?
- Did you count unparseable output, false approvals, and false rejections separately?
- How often did the system approve a record that required human review? How often did it return `null` when the evidence supported an automatic decision?
- Are there records with exactly one blocking feature, with none, and with incomplete data?
- Did you report the number of examples and the denominator of each metric? Repeating one record with different seeds measures variability for that particular record.

<span id="16"></span>If both the block order and the explanatory sentence changed, one changed label cannot tell you the cause. Revisit the [four experimental variants](#2).

<span id="17"></span>Keep the chosen prompt with the reference answers and run conditions. Continue to the [first agent task](#agent-development) or consult the [classification examples](#9_1) and [prompt structure reference](#appendix-a_1) for a specific case.
