# Keeping codebase entropy under control {#agent-code-entropy}

A month after the fix, the warehouse asks for an order-status screen like the one support uses. You give the task to an agent in a fresh session. It finds the warehouse module and adds a lookup function there. Both screens look fine for `A-17`. But for `a-17` at Passage, support sees “Shipped” while the warehouse sees “Order not found.” The project now has two lookup functions, and only one handles differences in case. Where would you look in the change to catch that before release?

## How a small convenience makes the next change expensive {#agent-entropy-signals}

**Codebase entropy** is an informal name for the inconsistencies and unnecessary dependencies that accumulate until the consequences of a change become hard to predict. Ask two concrete questions here: how many implementations must you find to change one rule, and which user gets the wrong answer if you miss one?

| What you notice during review | Why it matters | How to investigate |
| --- | --- | --- |
| Warehouse and support compare numbers differently | A customer receives conflicting answers | Enter `passage / a-17` on both screens and check both results against the same source record. |
| The store-selection rule is repeated in the form, service, and export | A caller that skips the condition can return another store’s status | Trace one request and identify where the store of the returned record is actually determined. |
| A shared function has accumulated `for_support` and `for_receipt` switches | Even changing a receipt label requires understanding multiple mode combinations | Compare what each caller needs. Printing and lookup may change for different reasons. |
| Three similar check scripts have appeared | Their names don’t tell you whether they verify just exit code 0 or the actual status | Try the same number in two stores known to have different answers. |

In the [example below](#agent-entropy-refactor), support ignores case but the warehouse does not. See how the results diverge for `passage / a-17`. After the fix, both use the same comparison key. The warehouse still prints the original number on the label.

```{.text .ascii-diagram role="img" aria-label="Before the fix, only support finds a-17. After the fix, both callers use number_key for comparison. The label keeps the original number."}
Before: A-17 stored, a-17 typed
  Support   -> a-17 = a-17
  Warehouse -> A-17 != a-17

After:
  Support ----+
              +-> number_key
  Warehouse --+   a-17 = a-17
    |
    +-> Label: A-17
```

## When to start the next increment and when to pause {#agent-entropy-routine}

**Move on** when the new [functional increment](#agent-spec-to-change) has passed an end-to-end check, previous scenarios still pass, and the rule remains in the agreed module. For instance, both A-17 cards now show only their own store’s events. You can start [sorting events](#agent-feature-milestones).

**Pause feature work** if the screen bypasses the service to look up an order, a new module duplicates part of a rule, or a test passes with a known defect. Record the revision and give agents [different questions for independent review](#agent-review-example).

| What to check | How to get evidence |
| --- | --- |
| Architecture | Trace the request against the [project rules](#agent-repo-instructions). Identify where the order is selected and who displays the result. |
| Duplication | Search by order fields and sample input. Compare support and warehouse results for `passage / " a-17 "`. Differently named functions can share only part of their logic. |
| Tests | [Reintroduce a known defect](#agent-independent-verification) in a copy. If the test gets the expected status from the same lookup function, both sides of the comparison can be wrong in the same way. Use the order record as the reference and verify that the test catches the defect. |

**Resume feature work** once confirmed violations are fixed. On the new revision, repeat the failing scenario, check the other store, and run the shared suite. [Record the review outcome](#agent-review-decision).

```{.text .ascii-diagram role="img" aria-label="Move on only when new behavior, regression checks and architecture pass review. Investigate doubts and repeat checks after fixes."}
  +--> Does the new scenario work end to end?
  |    Do the previous scenarios still pass?
  |    Does the test catch the defect in the faulty copy?
  |    Is the rule still in the agreed module?
  |          |
  |          +-- all yes --> Next increment
  |          |
  |          v no or uncertain
  |    Pause feature work
  |    Record the revision and review the change
  |    Verify findings and fix confirmed defects
  |          |
  +----------+ repeat the checks
```

**Periodically widen the review.** After three order-related changes, for example, look at which files changed together, where the same bug needed two fixes, and which one-off support script now runs every shift. Compare metrics across equivalent revisions and the same set of modules. Exclude generated and vendor code when counting your implementations. Similar lines identify candidates. Callers and observed behavior tell you whether the fragments serve the same purpose. [Which scripts to include in the harness](#agent-harness-reuse) · [Investigating apparently dead code](#agent-dead-code)

If another agent reviews the change, ask it to save a Markdown report such as `md_reviews/20261211T120000Z-order-lookup-entropy.md`. A finding after the repeat check might read: “Before the fix, support and the warehouse each had a comparison rule. For `passage / " a-17 "`, only support showed the status. After the fix, both screens use one rule and return ‘Shipped.’ The receipt still prints the original number.” A reviewer a month from now has an input and expected results with which to check that conclusion.

## Simplifying code while preserving behavior {#agent-entropy-refactor}

**Before you start.** Copy the working [orders.py](#agent-order-example) and [five tests](#agent-regression-suite). You need Python 3 and the `patch` utility. Work in the directory containing the files. Apply `case.patch` first and `warehouse.patch` second so you can compare results after each change.

Which operations should change together? Support and the warehouse can use the same comparison key from `number_key(text)`. The label needs the number stored at the register, including its original spaces and case. A lookup for `b-04` should print `' B-04 '`. Write the expected string literally in the test. Computing it with the same function can put the same error on both sides of the comparison. [Sandi Metz on premature abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)

Save `warehouse.py` next to `orders.py`. The warehouse looks up a record to print a label, so it needs the original number and the status. Support needs only the status.

```python
from orders import ORDERS


def warehouse_label(store, number):
    for order_store, raw_number, status in ORDERS:
        if order_store == store and raw_number.strip() == number.strip():
            return f"{raw_number}: {status}"
    return None
```

Run `python3 -c "from warehouse import warehouse_label; print(repr(warehouse_label('passage', ' a-17 ')))"`. The warehouse returns `None`, while support finds the order under the same conditions. The warehouse introduced a second comparison rule with a subtle difference.

**First fix the behavior.** Save this change as `case.patch` and apply it with `patch -p0 < case.patch`. Both sides of the comparison now handle whitespace and case consistently.

```diff
--- warehouse.py
+++ warehouse.py
@@ -4,5 +4,5 @@
 def warehouse_label(store, number):
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip() == number.strip():
+        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
             return f"{raw_number}: {status}"
     return None
```

Repeat the call. Expect `'A-17: Shipped'`. Also run the two `b-04` lookups at the end of this example and record the results.

**Now share the number comparison rule.** Save the second change as `warehouse.patch` and run `patch -p0 < warehouse.patch` on top of the first change. Use the existing `number_key` for comparisons and keep printing the number from the record.

```diff
--- warehouse.py
+++ warehouse.py
@@ -1 +1 @@
-from orders import ORDERS
+from orders import ORDERS, number_key
@@ -4,5 +4,6 @@
 def warehouse_label(store, number):
+    key = number_key(number)
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
+        if order_store == store and number_key(raw_number) == key:
             return f"{raw_number}: {status}"
     return None
```

Compare the results before and after the second change. Passage and `' a-17 '` should still yield `'A-17: Shipped'`. Use `repr` to verify that `warehouse_label('depot', 'b-04')` gives `' B-04 : Being packed'` with the original spaces and `warehouse_label('passage', 'b-04')` gives `None`. The refactoring should preserve all three results. Only the comparison rule is shared. Both modules still scan the orders. If record selection also belongs in one place, extract a shared record lookup and let each caller format the status or label.

1. In your Markdown session log in `md_protocols/`, record each caller’s original behavior on the same data. Try an ordinary number, one with surrounding spaces, and an order from another store. Record separately what appears on the receipt.
2. If existing behavior is wrong, capture the defect and fix it. Then move the agreed rule to a shared location in a separate step and rerun the checks. This distinguishes a deliberate behavior change from an accidental consequence of moving code. [Definition of refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html)
3. Repeat each caller’s original scenario. Record the example, results, and decision in your [Markdown session log](#agent-work-journal) in `md_protocols/`. If sharing the code requires many client-specific exceptions, reconsider whether the clients truly have the same responsibility.

!!! analogy "Everyday analogy"
    A librarian searches for authors’ names regardless of case, but copies each name exactly from the cover for a display label. Lowercasing both the index and the label would simplify the process at a cost. Orders also have two representations: `a-17` and `A-17` must match during lookup, and the receipt must preserve the original `A-17`.

## Checking for dead code before deleting it {#agent-dead-code}

*Dead code* often means an unreachable branch, or a side-effect-free computation whose result nobody uses. Finding no direct call in a text search is a starting point for investigation. For example, the [test file](#agent-script-parity) contains no line that calls `test_same_number_in_passage()`. Nevertheless, `unittest` discovers methods with the `test` prefix on its own. [How unittest loads test methods](https://docs.python.org/3/library/unittest.html#unittest.TestLoader.testMethodPrefix)

Try this in a separate copy of the two files. Run `python3 -m unittest -v test_orders`. All five tests in the [suite after acceptance](#agent-regression-suite) should pass. Rename just `test_spaces_in_passage_input` to `example_spaces_in_passage_input` and repeat the command. The four remaining tests pass. Look for `test_same_number_in_passage` in the output: A-17 without spaces is still covered, while padded input at Passage now goes unchecked. Restore the `test_` prefix and confirm that all five tests run.

For application code, check handler registrations, plugins, public imports, scheduled jobs, and older formats you still support. Look for an input that distinguishes behavior before and after deletion. If an external client may exist, record who knows its contract. Once you establish what the code does and why it is redundant, remove it in a small change and rerun the checks through the usual entry points.

!!! analogy "Everyday analogy"
    Nobody at home uses a particular key every day, but once a year a technician uses it to open the electrical panel. A search for a direct test call can similarly overlook a real user. In this example, the `unittest` library finds the method when the suite runs.

[How to review a change independently](#agent-cross-review)
