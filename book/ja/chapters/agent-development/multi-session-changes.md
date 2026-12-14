# Delivering a change across several sessions {#agent-multi-session}

An operator at Passage can see an order’s current status, but a customer wants to know when it was handed to the carrier. You agree to add an event history to the order screen. You have an hour today and will pick up the work tomorrow in a different client. How will you know which part you can already show support?

```{.text .ascii-diagram role="img" aria-label="The first session checks both cards and records the revision, data and result. The next session repeats the check. Investigate discrepancies before moving on to sorting."}
Session 1: check both A-17 cards
  |
  v
Spec entry --> log with revision, data and result
  |
  v
Session 2: repeat the two-store check
  |
  +--> Mismatch: verify the revision and data
  |
  +--> Result confirmed: check the order of events
```

## Define milestones the operator can see {#agent-feature-milestones}

Ask the agent to write the scenarios and acceptance criteria in the Markdown specification `md_specs/order-history.md`. Track the state of each scenario alongside it. Here is how that note might look after the first session.

| Scenario | How you will check it | Where it stands |
| --- | --- | --- |
| Events belong to the selected order | Depot’s A-17 has a “Ready for pickup” event. Passage’s A-17 has a “Shipped” event. Open both order screens. Each should show only its own event. | Verified on the test build |
| Events appear from earliest to latest | Supply two events for the Passage order in reverse order on the same day. The screen should list “Received” at 09:00 before “Shipped” at 11:00. | Next check |
| An existing order has no events yet | Open that order. Its number and current status are visible, with “No events yet” underneath. | Still to implement |

In the first session, ask the agent to take **one scenario** all the way to the operator’s screen. Ask to see the result for both stores. If only the API response is ready, record that and leave the screen check open. Put the revision, test data, and steps to repeat the check in the Markdown session log `md_protocols/20261211T090000Z-order-history-claude.md`. Link to that log from the verified row in the specification. The table helps you pick the next scenario. The log tells you what evidence earned the previous row its status.

## Starting the next session {#agent-next-milestone}

Suppose you used Claude Code yesterday and open the same working copy in Codex today. Include the table and the latest log entry with your request.

> Check the revision and repeat the two-store check. If each order still shows only its own event, work on the event order at Passage. Record what happens when the later event arrives first in `md_protocols/20261212T090000Z-order-history-codex.md`. Return the path to this Markdown file.

If the first check already disagrees with the log, find out which revision and data you are looking at. Once the ordering check passes, update the second row and leave the empty-history case for the next session. Before delivery, run all three scenarios on the same final revision and update the operator’s Markdown guide in `docs/order-history.md`. That will catch a regression such as the order screen failing to open once it tries to sort an empty history. [Working incrementally across agent sessions](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

So far you have been working on the support screen. Suppose the warehouse now wants its own lookup. [Maintaining one lookup rule across several callers](#agent-code-entropy)
