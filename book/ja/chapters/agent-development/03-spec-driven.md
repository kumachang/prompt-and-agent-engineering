# Spec-driven development {#agent-spec}

“Find the order by number” is enough for someone standing behind the counter. They already know which store they are in. An agent changing the lookup service needs that condition spelled out. In *spec-driven development* (SDD), you write down the agreement with the operator before implementation and keep an example you can check alongside it. If you open the project in another client tomorrow, give it the same file. [A workflow from GitHub Spec Kit](https://github.com/github/spec-kit)

## A one-page specification {#agent-spec-example}

Ask the agent to write the specification for this feature in Markdown at `md_specs/order-status.md`. The excerpt below gives the implementer and the independent reviewer the same starting point.

**Goal.** An operator selects a store they can access, enters the number from a customer’s message, and sees the order’s status at that store. The team has agreed that an order number is unique within a store after trimming surrounding whitespace and normalizing case.

| Rule | Acceptance example |
| --- | --- |
| The store is part of the lookup | For A-17, Depot returns “Ready for pickup” and Passage returns “Shipped.” |
| Case and surrounding spaces do not affect the result | At Depot, `" a-17 "` finds A-17, and `b-04` finds the stored number `" B-04 "`. |
| A miss ends the search in the selected store | If only Depot has B-04, an operator at Passage sees “Order not found.” |
| Viewing the status leaves orders unchanged | Copy the records, perform a lookup, and compare the entire list with the copy. Try both a hit and a miss. |

Once you agree on the specification, the agent uses it to change `orders.py`, add checks to `test_orders.py`, and update the lookup guide in `docs/order-status.md`. A change in limits or response format also calls for updates to the affected API reference pages and examples. Link the implementation, guides, verification log, and independent review from the specification. [Where to keep the results](#agent-project-records)

Distinguish the rule from the implementation decision. “The store is part of the lookup” applies to an in-memory list and to a SQL query. Three orders in a list are enough for the first exercise. In production, deciding which stores an operator may select is an access-control question. The [local example](#agent-order-example) assumes access to both stores. [Checking that records survive unchanged](#agent-acceptance-evidence)

!!! analogy "Everyday analogy"
    When you order a wardrobe, you specify that a long coat must fit under the rail. The carpenter chooses how to mount the rail. Similarly, specify whose order status the operator will receive and leave the storage design to the developer.

## From specification to change {#agent-spec-to-change}

1. Choose one functional increment, a small result the user can already verify. Follow a request from the operator’s command through to the status. Add the same number at the other store. This second example exposes a defect that the first example misses.
2. Write down who supplies the store code, which function looks up the order, and how the caller handles a miss. These three questions help you see whether everyone understands the interface.
3. Tie each rule to something you can observe. Read the status in the response. To check a miss, use a number known to exist only at the neighboring store. Write down expected results before running the checks.
4. If a test expects an automatic search in the neighboring store, revisit the agreement with support. If the owner changed the rule, update the specification, example, and check together. If the rule still stands, correct whichever test or line of code contradicts it.

When a rule permits two outcomes, keep the example under open questions in `md_specs/order-status.md` and ask the data owner to decide. For example, `a-17` and `A-17` at the same store produce the same normalized key. Until the owner decides how to handle duplicates, neither row is a reliable reference.

## When to ask for a plan before the first edit {#agent-research-plan}

After [project orientation](#agent-session-warmup), you have a specific assignment. A customer gives a tracking number, but the operator can only search by order number. You agree that the operator must be able to find the order by its tracking number at the selected store. Older orders without shipments must still be searchable by order number. Which code needs to change?

Ask the agent to investigate before editing.

> Trace where the tracking number is stored and how the form calls the lookup. Show the existing interfaces, propose the smallest change, and tell me how you would check both searches. Return the plan as Markdown in the chat and leave the working files as they are.

Suppose the first plan proposes adding a field to the import. When you review the shipping client together, you find an existing call that takes a store and tracking number and returns the order number. You can drop the import change from the plan.

Walk through the revised plan. The form sends the type of number entered. For a tracking number, the service obtains the order number and runs the existing lookup in the same store. Once agreed, save the plan and acceptance criteria for this feature in `md_specs/tracking-lookup.md`. Include checks for both ways of finding an order. Look up a known shipment, then use an order number to find an older order. If it is unclear whether the shipping service scopes its response to the selected store, record that question and verify the contract before implementation. For a local fix whose cause you have already reproduced, the [shorter loop](#agent-first-run) is enough. [An example execution plan in the OpenAI Cookbook](https://developers.openai.com/cookbook/articles/codex_exec_plans)

Next, [prepare the agent’s working environment](#agent-harness).
