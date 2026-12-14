# Budgeting tokens and context space {#agent-context}

Suppose you open a fresh session to reproduce the complaint from the operator at Passage. What does the agent need from the earlier work? Give it the path to `orders.py`, the operator’s command, and the expected status. In that file it can read the lookup function, its caller, and both records numbered A-17. Open the full support history only if you have a question it can answer.

## The budget for one call {#agent-context-window}

Instructions, tool descriptions, history, code, and tool results can all take up context space. Leave room for output too. Suppose our model has a shared 16,384-token window and our application sends the entire accumulated history without automatically shortening it.

| What uses space | Tokens |
| --- | ---: |
| Instructions and tool descriptions | 1,600 |
| Current task history | 2,400 |
| Source excerpts and results already selected | 4,000 |
| Reserved for the answer | 2,048 |
| **Remaining for new input** | **6,336** |

A 9,000-token log won’t fit in the remaining space. You can keep the full text output in `md_protocols/artifacts/20261210T101500Z-order-status-claude.log`. Put the command, exit code, lines around the first meaningful error, and a relative link to the `.log` file in the Markdown session log. The agent can find the first error in the file and read just the relevant range of lines. In practice, the *chat template* adds tokens of its own. Use the formatted input length and the chosen API’s limits. A model may have a separate output limit, and reasoning tokens may use part of the budget. [Context window](#11-context-window) · [Reasoning budget](#51-thinking-budget)

## The budget for the whole task {#agent-context-cost}

The context window limits one call. Total usage grows with every call, including retries and parallel agents. Three attempts that each use 1,900 input and 300 output tokens consume 6,600 tokens. One prepared attempt with 3,600 input and 800 output tokens uses 4,400. These counts describe the work. Calculate monetary cost separately using the input, output, and cached-input rates. A cache hit can speed up processing a repeated prefix, but the prefix still occupies context space. [Token economics](#56-token-economics) · [Prompt caching](#37-prompt-caching)

Search for the function by name and read it alongside its caller. In our prototype, see which store `main` passes to `find_status`, then check what the lookup compares it with. During diagnosis, before applying the fix, distinguish established facts from the open question in the Markdown session log `md_protocols/20261210T101500Z-order-status-claude.md`.

```text
Given: depot and passage have different orders numbered A-17.
Verified: the passage operator gets “Ready for pickup,” expected “Shipped.”
Source: orders.py, the sample records and the call to find_status.
Next step: check whether find_status compares the store code.
```

Include the working revision and the path to the full output in the session log. When comparing ways to complete the same task, count tokens through to an accepted result, including retries. [Handing over work with a log](#agent-handoff)
