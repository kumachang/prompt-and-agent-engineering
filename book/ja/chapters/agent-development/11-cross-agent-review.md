# Independent review based on what can go wrong {#agent-cross-review}

Your agent proposes simplifying the lookup. The implementer’s log in `md_protocols/` shows that A-17 at Depot is still ready for pickup. What will an operator at Passage see when only Depot has the order number? Open a separate session for an independent check. You can use your usual client or, for example, Kimi Code CLI, provided it can access the revision under review and run Python locally. [Kimi Code CLI](https://github.com/MoonshotAI/kimi-code)

## What to give a reviewer {#agent-review-input}

Give the agent the original revision, the proposed revision, the diff, the agreement with the operator, and the command to run. You can discuss the author’s explanation once the reviewer has obtained its own results. Start with one request:

> Check whether an operator at Passage can see another store’s order status. Only Depot has B-04. Look it up in both stores and compare the results with the records in `orders.py`. For each store, report the command, expected status, actual response, and exit code. Save a Markdown report at `md_reviews/20261210T112000Z-order-status-kimi.md` and leave the source code unchanged.

You can repeat the query that exposed a discrepancy. If the form changed, also ask the reviewer to trace a request from store selection to the on-screen message. If an external tool changed, check whose permissions it uses and what it writes to the log.

## Combining findings and deciding whether to merge {#agent-review-decision}

You can give an agent the revision under review and this assignment:

```text
Check the interface boundaries. Trace one request from store selection to the operator’s message.
For each finding, identify the location, affected user, input, expected result, and observed result.
If you ran an example, give the command. If the finding comes from reading code, name the function and condition.
List unresolved requirements and scenarios you did not check. Save a Markdown report at
md_reviews/20261210T112000Z-order-status-interfaces.md. Include the revision, a link to the spec, and the commands I can use to repeat the check.
```

Here is an excerpt from the file in `md_reviews/` with an illustrative revision. When reviewing local edits, include a link to an accessible snapshot or a patch against that commit so another agent can check the same code.

```markdown
# Order lookup review · interface boundaries

Revision checked: order-status at commit 82bd913, clean working copy.
Criterion: [return the selected store’s status](../md_specs/order-status.md).
Finding R1 · open. An operator at Passage gets another store’s order status.
Repeat from the project root: python3 orders.py --store passage --number A-17
Expected “Shipped,” exit 0. Observed “Ready for pickup,” exit 0.
The caller in orders.py passes store, but find_status compares only the number.
The CLI was checked. The web form was not run on this revision.
```

Group the findings by cause and consequence. If two agents find that the lookup ignores the store, you have two observations of one defect. A whitespace discrepancy has its own input and fix. If the agents disagree on whether you can index orders by number alone, ask them to retrieve both A-17 statuses in turn. Resolve questions about what the operator should see with the requirement owner.

| Review outcome | Action before merge |
| --- | --- |
| A criterion is demonstrably violated | Give the implementing agent the input and observed failure. After the fix, ask the reviewer to repeat that input and check the other store. |
| A promised scenario is missing | Ask the requirement owner whether it belongs in this release. If so, assign the implementation and check. If it is deferred, record the decision. |
| A simplification is proposed or an older defect discovered | Establish its effect on the current change. If deferred, identify an owner and when to revisit it. |
| Two machines give different results | Compare revisions, data, commands, and environments. Record a reproduction on a shared snapshot or the remaining question. |

After the fix, identify the new revision. The reviewer repeats its example. You run the operator’s end-to-end scenario on the final version and decide whether to accept the change. Support needs a short result: “For A-17, the verified version shows ‘Shipped’ at Passage. Depot’s order still shows ‘Ready for pickup.’” The implementer records the fix in their Markdown log in `md_protocols/`. The reviewer saves the repeat check as a new `.md` file in `md_reviews/`, linking the original finding and the fixed revision.

Compare the [project layout](#agent-project-records) with the acceptance evidence. Start at `md_specs/order-status.md`. Beside the rule “search the selected store,” add relative links to `../orders.py`, `../test_orders.py`, and `../docs/order-status.md`. One example is enough for the operator guide: `python3 orders.py --store passage --number A-17` prints “Shipped” and exits with code 0. Beside that rule in the spec, add a note like this:

```markdown
Verified through the CLI. See the [acceptance log](../md_protocols/20261210T111000Z-order-status-acceptance.md)
and [follow-up review](../md_reviews/20261210T114500Z-order-status-recheck.md).
```

The first link gives the engineer the command and observed result. The second identifies the verified revision and links back to the original finding.

## A single implementer, an independent reviewer, or parallel work {#agent-work-patterns}

| Arrangement | When to use it | What to provide |
| --- | --- | --- |
| One agent works sequentially | The cause is unknown and each step depends on the last observation | The operator’s report, fictional orders, and expected status. |
| An implementer and a separate reviewer | Self-review might repeat the author’s blind spot | The specification, changes, and service startup instructions. The reviewer looks for an input that violates the rule. |
| Two agents work in parallel | The contract is agreed and changes touch separate files | Assign the lookup and command in `orders.py` to one agent and the checks in `test_orders.py` to the other. Give both the expected-results table. |

If a lookup returns `None` for a miss while its caller expects an exception, their integration might display a literal `None` in place of “Order not found.” Each part could pass isolated tests written around incompatible expectations. Agree on one miss example before splitting the work. Separate Git worktrees let each agent edit files and run checks independently. After merging, repeat the shared scenario. [Agent workflow patterns](https://www.anthropic.com/research/building-effective-agents) · [Git worktrees](https://git-scm.com/docs/git-worktree)

## Delegating one research question to a subagent {#agent-delegate-research}

The warehouse wants the lookup command to return JSON. You are managing the change in your main session. Before changing the output, you need to know who reads its current format. If tracing callers will take time, the main agent can delegate that question to a **subagent**, a separate agent that investigates a limited question and brings its findings back to the main session. If you already know the one script involved, it is quicker to open it yourself.

> On the same revision, find the callers that read the text printed by `orders.py`. For each one, identify the file and the line or condition that depends on the format. Give one input for which replacing the text with a JSON object would break the check. Leave the files unchanged. Return your findings to the main session in a short Markdown message. Mention any external consumers that remain unknown.

You can check the answer against the [support scripts](#agent-script-inventory). For example, `check-passage.sh` compares the entire line with “Shipped.” For A-17, `{"status":"Shipped"}` would fail that comparison even if the command exited with code 0. The main agent opens the script and checks the condition. You now have a reason to keep text as the default and propose a separate JSON mode for the warehouse. The subagent reports back in the chat, the main agent records the finding in its Markdown log in `md_protocols/` and updates the plan, and you decide what compatibility to preserve. [Delegating focused investigations](https://www.anthropic.com/research/building-effective-agents)

## When a change crosses several boundaries {#agent-review-example}

One reviewer can cover several questions for a local change. When a shared service and its callers change together, give agents the same revision and different assignments. Have each investigate their risk independently before you [compare findings](#agent-review-decision).

```{.text .ascii-diagram role="img" aria-label="Review behavior, interfaces and duplication independently on one revision. Reproduce the findings before deciding."}
Same specification and revision
  |
  +--> Behavior: whose status does the operator see? ---+
  +--> Interface: where does store go? -----------------+
  +--> Duplication: where are numbers compared? --------+
                                                        |
  +-----------------------------------------------------+
  v
Compare observations and reproduce the failures
  |
  v
Decide how to address each finding
```

| Viewpoint | What to ask | Evidence to request |
| --- | --- | --- |
| Architecture and anti-patterns | Trace the order number from input to response. Has a global “current store” made one request depend on another? | The decision point, dependency direction, and a possible failure scenario. |
| Implementation coverage | Match each promise to the operator with behavior the operator can reach. What happens after a miss at Passage? | The rule, the path checked, and any remaining gap. |
| Bugs and regressions | Try the same number at two stores and a number stored with surrounding spaces. | A minimal input, expected output, and actual output. |
| Code and module simplicity | How many places must change for one comparison rule? Which callers justify new classes or modes? | Concrete callers and a simpler implementation with equivalent behavior. |
| Interface boundaries | Who supplies the store, who finds the order, and who turns `None` into a message? | Boundary inputs and outputs, plus a check using the actual caller. |
| Test quality | Which input distinguishes the broken version from the fixed one? If a test changed, what agreed requirement justifies its new expectation? | The control query on both versions and the changes to the tests. [Independent acceptance example](#agent-independent-verification) |
| Permissions and data | If an external tool is involved, who checks the operator’s store access? What changed in executed scripts and dependencies? | One permitted and one denied case using test data, the verified tool revision, and a log without unnecessary fields. |

Save the [working service](#agent-order-example) and [five tests from acceptance](#agent-regression-suite) in a separate directory and confirm that `python3 -m unittest -v test_orders` passes. Below is a simplification an agent might propose. To see its effects, replace just the definition of `find_status` in your copy.

```python
def find_status(orders, store, number):
    key = number.strip().casefold()
    for order_store, order_number, status in orders:
        if order_number.casefold() == key:
            return status
    return None
```

First write down your own observation from each viewpoint, then compare it with the analysis.

| Reviewer | Observation | Implication |
| --- | --- | --- |
| Behavior | `python3 orders.py --store passage --number A-17` prints “Ready for pickup.” Expected “Shipped.” | The operator’s request reproduces the defect. The status exists, but it belongs to another store. |
| Interface | The command passes `store`. The function also receives `order_store`, then returns the first row with a matching number. | This explains the first finding. The fix does not require changing the command’s interface. |
| Simplicity | The query passes through `strip().casefold()`, but the stored number goes through only `casefold()`. For `depot / b-04`, the program says “Order not found.” | This is a separate discrepancy. The existing `number_key` rule suits both sides of the comparison. |

**Why did one test pass by accident?** Only Depot has `" B-04 "`. In the broken function, spaces in the stored value mask another bug: the missing store comparison. Watch the two results as you restore the rules one at a time.

| Lookup version | `depot / b-04` | `passage / B-04` |
| --- | --- | --- |
| Code above | Order not found — wrong | Order not found — expected, but only because of the spaces |
| Only number comparison fixed | Being packed — correct | Being packed — belongs to the other store |
| Store comparison restored as well | Being packed — correct | Order not found — correct |

After the review, restore the working function and run all five tests. Take stock with the [agentic development checklist](#agent-practice-checklist). On a second pass, [turn the check into a skill](#agent-skills).
