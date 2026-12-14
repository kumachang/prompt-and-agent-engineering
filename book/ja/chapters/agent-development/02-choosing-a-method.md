# Where to start on a task {#agent-methods}

Before assigning work to an agent, find out what you still need to learn. If you have already reproduced the complaint in OpenCode, you can ask for a fix in the same session. But if support is still deciding whether `0017` and `17` identify the same order, the next step is yours. Ask the agent for an example that shows the difference and discuss it with the data owner.

## Three situations in the order lookup {#agent-method-fit}

| Situation | First step |
| --- | --- |
| You know what the operator should see | Write down the input and expected status. Reproduce the failure in a test, fix the lookup and rerun the test. Keep it to catch a regression. |
| You don’t know how an old register stores numbers | Inspect a few anonymized import rows. Give the investigation one question: can the same number appear in different forms? This short investigation is called a *spike*. |
| Support and the warehouse disagree about `0017` and `17` | Ask the data owner whether they represent one order or two. Record the decision and example in the Markdown specification `md_specs/order-status.md` before changing the comparison. |

!!! analogy "Everyday analogy"
    A loose door handle calls for tightening a screw and testing the handle. If the screw size is unknown, try one for fit. Ordering a fitted kitchen calls for agreeing on a drawing first: perfectly built cabinets can still leave too little room for the dishwasher. The same choice comes up in software. Fix a known typo directly, inspect a sample to learn a data format, and agree on the response to a missing order with the people who answer customers.

## Choosing a development approach {#agent-method-combine}

A known typo calls for a direct edit and a quick rerun. If another change could easily reintroduce a bug, start with a failing test (test-driven development, or TDD). If the intended behavior needs agreement, start with a [specification with examples](#agent-spec). This is the basis of spec-driven development (SDD).

When operators and developers need a shared vocabulary, write a “given–when–then” scenario (behavior-driven development, or BDD). When separate teams build the form and service, agree on the request fields and responses first (contract-first development). You can combine the two: the scenario describes what the operator sees, and the contract specifies what the form receives. [Example scenarios](https://cucumber.io/docs/gherkin/reference/) · [Contract tests](https://martinfowler.com/bliki/ContractTest.html)
