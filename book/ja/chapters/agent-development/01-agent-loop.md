# Part 4. Agentic software development {#agent-development}

**Workspace for Part 4.** Create an empty directory. You need an editor, a terminal and Python 3 with its standard library. Check `python3 --version`. You should be able to read a Python function and run a command from the directory containing a file. Save [orders.py](#agent-order-example) first, then add [the tests](#agent-script-parity). You can check the lookup manually.

You maintain order lookup for two stores in the same retail chain, Depot and Passage. An operator at Passage files a ticket: “I looked up A-17. The screen says ‘Ready for pickup,’ but the customer has a shipping notification.” Support has checked the records. Passage’s A-17 has shipped. Depot has **a different order with the same number**, and that one is ready for pickup. You have the complaint and two known results. What would you check first?

For your own project, start with the [agent harness](#agent-harness) and [directory layout](#agent-project-records). After the first change, decide [whether to move on](#agent-entropy-routine). Use the [checklist](#agent-practice-checklist) to assess your current practices.

## How an agent works in a repository {#agent-loop}

To delegate the fix, open the exercise folder in [Claude Code](https://code.claude.com/docs/en/overview), [OpenCode](https://opencode.ai/docs/) or another agent client. Allow it to work in that folder and run Python locally. The lookup on three fictional orders runs offline and needs no store credentials or production database. The listings were tested with Python 3.12.

You set the goal and decide what result you will accept. The model proposes a step, such as locating the lookup function. The client checks permissions, runs the approved command and returns its output to the model. Based on that output, the model can propose another check, ask you a question or report the result. [How a model calls a tool](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="The model chooses a step. The client runs a permitted command and returns its output to the model. Questions and results go to you."}
Goal and acceptance criteria
  |
  v
Model chooses the next step <----------------+
  |                                          |
  +--> Question for you or a report          |
  |                                          |
  v                                          |
Client checks permissions                    |
  |                                          |
  +--> Permitted command --> output ---------+
```

## Try the first check yourself {#agent-first-observation}

### The orders and a working orders.py {#agent-order-example}

<span id="agent-index-example"></span>

Start with a **working version** so you know what the right result looks like. You will change one line in a copy to reproduce the operator’s complaint. `depot` and `passage` identify two stores the operator can access. Notice the third order: the register stored its number with spaces on both sides.

| Store | Number as stored | Status |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | Ready for pickup |
| `passage` (Passage) | `A-17` | Shipped |
| `depot` (Depot) | `" B-04 "` | Being packed |

Save the working example as `orders.py`. The command passes a store and an order number to `find_status`. The function scans the rows and returns the status of the first matching record. On a match, the command prints the status and exits with code 0. Otherwise it prints “Order not found” and exits with code 1.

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

### Find the bug and verify the fix {#agent-first-run}

In your working copy of `orders.py`, remove just `order_store == store and` from the lookup condition. Give the agent the operator’s request:

> Order A-17 at Passage has shipped, but the lookup says “Ready for pickup.” Reproduce the problem and fix the lookup. Save the commands and actual results for both stores before and after the edit in the Markdown log `md_protocols/20261210T101500Z-order-status-claude.md`. Preserve the original order records.

Run these commands before and after the change. You can also run them independently of the agent.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

Before the fix, the number matches the first row for both queries. Both commands print “Ready for pickup” and exit with code 0. The fix must match the store and number in the same record. Compare the change with the working version above. Depot should still show “Ready for pickup,” and Passage should now show “Shipped.” Repeat both commands and check the agent’s results against the table. In Bash, `echo $?` displays the last command’s exit code.

## When the agent keeps editing and the bug persists {#agent-debug-hypotheses}

Imagine the service now has a web form. The command line says “Shipped” for A-17 at Passage, but the operator still sees “Ready for pickup” on screen. The agent proposes rewriting `find_status` again. You have two plausible explanations already. The form might send the wrong store code, or it might display a stale result. Another lookup edit won’t tell you which happened.

> Pause the edits. Select Passage in the test form and enter A-17. For that same request, record the store code the form sent, the status the API returned, and the status on screen in your Markdown session log in `md_protocols/`.

Suppose the request contains `passage` and the response says “Shipped.” If the form displays “Ready for pickup,” ask the agent to trace what the form does with that response. If the request already contains `depot`, first check how the selected store gets into the request. If the agent only has terminal access, you can capture the request and response in your test browser. Until then the cause is open. After the fix, repeat the operator’s steps through the form.

Here, support already knows what the operator should see. Where do you start if an order is missing from the selected store and nobody has decided what the screen should say? [Choosing an approach](#agent-methods)
