# From a question to a verified result {#book-conclusion}

An operator asks, “Where is order A-17?” After four parts of the book, you can trace the whole path to an answer.

1. **What data do you need?** Two stores use this number. The application takes the selected store from the interface or asks the user to specify it. When it contacts the system of record, it verifies permission to read that store’s orders.
2. **What should the model do?** It can extract the number from the request and propose a lookup call. A decoding grammar constrains the form of its arguments. If generation hits a token limit, the object may be incomplete. The application first parses a complete object, checks the number against the request, and gets the current status from the store’s order record.
3. **How do you check the prompt?** Save two versions with the same rules and data, changing only their order. Compare them on the same inputs, including a request without a store. Valid JSON that invents a store is an error.
4. **How do you accept the agent’s work?** Check the result through the operator’s interface. In the example, Depot should show “Ready for pickup” and Passage “Shipped.” Check a missing order and verify that the source records survive unchanged. Save the command, expectation, and observed result in the Markdown session log in `md_protocols/` so the next person can repeat the check.

**Check your understanding.** The model printed the same status five times, the schema accepted the response, and the trace shows no store record. What have you established? Repeatability on those runs and the form of the answer. To answer the customer, you still need the record from their store. [Verifying the source](#rag-evidence) · [Acceptance from the operator’s point of view](#agent-acceptance)
