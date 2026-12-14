# When execution stops before the response arrives {#agent-recovery}

In the [task log](#agent-work-journal) you found the command and repeated the order lookup. Now consider a different request. A customer wants their parcel held longer, and the operator authorizes creating one ticket. Your agent sends the request and loses the connection. The log shows it was sent but contains no ticket number. Asking another agent to “finish the job” could create a second ticket. How do you find out what happened to the first one?

The model context holds what the agent saw on the current step. The Markdown log tells you and a new agent why the operator requested an extension. To check the outcome with the service, the program needs **durable operation state**: the key, parameters, and last confirmation. Save the key before sending and keep it somewhere accessible after a restart. The example uses a database file. If the working directory can disappear along with the process, keep the state outside it. [How idempotency keys work](#tool-idempotency)

In the first exercise the service created ticket `T17`. The `X` marks the lost reply. If the service cannot confirm creation during lookup, the outcome remains unknown.

```{.text .ascii-diagram role="img" aria-label="The client saves op-42 before sending. The service creates T17 but the reply is lost. After restart the client looks up the same key and saves the confirmation."}
Client                Service
  |                       |
  | save op-42            |
  |--- create (op-42) --->|
  |                       | T17
  |          X <-- reply -|
  |                       |
  | restart               |
  |--- lookup (op-42) --->|
  |<--------- T17 --------|
  | save T17              |
```

## Two runs, one ticket {#agent-recovery-exercise}

**Before you start.** In a fresh directory, run `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. A version number confirms that the module is available. Use a separate directory for each scenario so it starts with its own journal.

Some familiarity with SQLite tables and transactions helps with this optional example. Save `recover_ticket.py` in a new, empty directory. One SQLite database represents the application log, the other the pickup counter’s service. The session handles request `request-7` for order `passage / A-17`, saving `op-42` as the external operation key. In a real system, distinct requests get distinct keys.

This example fixes the IDs `request-7`, `op-42`, and `T17`. Neither database stores the order parameters. `INSERT OR IGNORE` prevents a duplicate insert for a unique key but does not check whether the parameters match. In a service, store them with the key and reject reuse with different parameters.

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("No such operation in the log.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print("Service response lost. Operation", operation, "awaits reconciliation.")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("Creation has not yet been confirmed.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("Service confirmed ticket", receipt[0])
```

1. Run `python3 recover_ticket.py send`. The script commits both transactions and exits with illustrative code 75 where the response is lost. For this request, `session.db` contains an operation key and an empty result field. The ticket already exists in `service.db`.
2. Run `python3 recover_ticket.py resume` in the same directory. The new process reads the key, asks the service for the result, and reports “Service confirmed ticket T17.” Repeat `resume`. The ticket number stays the same and there is still only one ticket.
3. From a fresh, empty directory, start directly with `resume`, pointing to the same script. Expect “No such operation in the log.” The program reports only a request for which it has a saved key. If the key exists but the service cannot confirm the outcome, leave the operation pending reconciliation.
4. In another empty directory, copy the script and insert `raise SystemExit(75)` immediately before `service = sqlite3.connect("service.db")` at the top level. Run `send`, remove the inserted line, and run `resume`. Expect “Creation has not yet been confirmed,” exit 1. The log already holds the key, but the service has no ticket. The key alone cannot establish success.

Once you have confirmation, append “The system of record returned T17 for op-42” to the Markdown recovery log in `md_protocols/`. You can now give the operator the ticket number. If the customer later asks for the order’s current status as well, look it up again using the operator’s permissions. It may have changed since the ticket was created.

!!! analogy "Everyday analogy"
    A register runs out of paper immediately after payment. The cashier still has the transaction number, and the payment system has the result. The next cashier uses the number to verify the payment and print confirmation. A note saying “the customer came in to pay” explains the circumstances but establishes neither that payment succeeded nor that it is safe to charge again.
