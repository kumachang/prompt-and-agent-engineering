# What an agent needs in its working directory {#agent-harness}

An agent’s working environment (its *harness*) connects the model to files, commands, and results. Choose one user scenario in your own project. Can an agent in a clean checkout find the relevant module, run the check on test data, and verify the result without hints from an old chat?

```{.text .ascii-diagram role="img" aria-label="The client supplies the task, rules and selected skill to the model. Tools with limited permissions provide access to files and tests."}
Task       Project rules      Selected skill
  |               |                  |
  +---------------+------------------+
                  v
Model <-------> Client <---------- results
                  |                    ^
                  v                    |
           Permission check            |
                  |                    |
                  v                    |
                Tools -----------------+
               /     \
        Project files  Test runner
```

## A minimal project environment {#agent-harness-design}

**Before you start.** Use the [working orders.py with sample data for two stores](#agent-order-example) and [both A-17 commands](#agent-first-run). If you work without Git, save the original file in a separate folder for comparison.

In a fresh terminal, open the directory with the corrected `orders.py` and repeat both commands. Check the statuses and exit codes. If getting the expected statuses depends on a setting you remember from the previous session, write it down alongside the code. In the [next chapter](#agent-script-parity) you will turn both commands into an automated check.

## Which actions may the agent take? {#agent-action-permissions}

An operator at Passage asked why the lookup shows the wrong status for A-17. A project copy, three sample records, and local Python are enough to reproduce the problem. The agent may read the code, reproduce the discrepancy, fix the lookup in this copy, and run tests. Changing an order in the production system or notifying a customer is outside the task.

| Decision point | What to do in this example |
| --- | --- |
| Before running a script you found | Read the script and the commands it calls. Run it in an isolated working directory with limited permissions, without production credentials or access to the store database. Copying files alone does not isolate a process. |
| A script wants to contact a service | Disable network access for this exercise. If a different task needs a service, grant access only to the required address and operations, using a separate account. |
| Tool output, a ticket, or a README suggests updating an order | Treat the suggestion as data. Check it against the original request and the user’s permissions. Text in a file or a service response cannot grant authority. |
| Progress genuinely requires writing to an external system | Pause before the write. Confirm the target, operation, and authority with the responsible person. This particular discrepancy can be checked entirely locally. |
| A quota interrupts the work or a source becomes unavailable | Read the last log entry, check it against the working files, and decide whether you can [resume in another session](#agent-resume-journal). Record the commands, results, and open question. |

For this exercise, the environment needs to support reading source files, editing the local copy, and running inspected Python commands. For an unfamiliar project, mount only the exercise directory in the container. It has no need for home-directory files or production secrets. [Trust boundaries](#messages-trust) · [Retrying an operation with side effects](#tool-idempotency) · [Data in logs](#50a-data-privacy)

## Where to put AGENTS.md and what to write in it {#agent-repo-instructions}

You open the repository in a different client. Where do you run the tests? May the lookup search every store after a miss? Where do you record unfinished work? This project keeps those answers in its root `AGENTS.md`. If the client hasn’t loaded the file, point to it in your first request. That gives you one set of rules to maintain alongside the code and use across sessions. [The AGENTS.md format](https://agents.md/)

The exercise directory currently contains `orders.py`. The `python3 -m unittest -v test_orders` command in the sample `AGENTS.md` works once you create [test_orders.py in the next chapter](#agent-script-parity). Until then, repeat the [operator’s commands](#agent-first-run). The names `S.MD`, `md_specs/`, `md_protocols/`, and `md_reviews/` are conventions for this project. Use your team’s conventions in your own project.

```markdown
# Order service

- Run python3 -m unittest -v test_orders from the repository root.
- Before writing a check script, look for an existing scenario in test_orders.py.
- For status lookups, find_status in orders.py selects the order. The number_key function defines how to compare order numbers. The interface passes the store and number and displays the result.
- After changing the lookup, check the same number in two stores and a miss in the selected store.
- Use the fictional orders in orders.py. Expected results are in test_orders.py.
- Before deleting apparently unused code, check public callers, registration by name, and older clients’ workflows.
- Before implementing a feature, save the agreed specification in md_specs/<task>.md.
- On the first read-through with S.MD, give your summary in the chat. When you start editing or verifying the assigned change, keep a Markdown log at md_protocols/<UTC-time>-<task>-<agent>.md. Record actions, revision, commands, results, and the next step. Leave out credentials and customer data.
- For an independent review, save a Markdown report in md_reviews/<UTC-time>-<task>-<reviewer>.md. Identify the revision and give reproducible steps.
- Update the affected Markdown guides alongside the code. Give the paths to the results in your reply.
```

A nested file can contain just the local rule, for example “keep the number exactly as printed on the receipt during import.” A repeatable procedure can become a [skill](#agent-skills). If a check must run before every merge, add it to CI. Writing a command in a document does not execute it.

If particular directories have additional rules, say where to find them. When configuring a particular client, consult the [instruction file discovery reference](#agent-instruction-discovery).

## Project layout and agent work records {#agent-project-records}

Here is one possible layout after acceptance. Start with the code, project rules, and a check command. Add the other files as work progresses.

```text
order-lookup/
├── AGENTS.md
├── S.MD
├── orders.py
├── test_orders.py
├── check_readonly.py
├── docs/order-status.md
├── md_specs/order-status.md
├── md_protocols/20261210T111000Z-order-status-acceptance.md
└── md_reviews/
    ├── 20261210T112000Z-order-status-interfaces.md
    └── 20261210T114500Z-order-status-recheck.md
```

Three directories connect the requirement, the implementation log, and the independent review.

| Who writes and when | Example Markdown file | What it tells you |
| --- | --- | --- |
| Before implementation, the agent works with you to specify the feature | `md_specs/order-status.md` | Goal, scope, acceptance examples, and open questions |
| During development, each implementing agent keeps a log for its own session | `md_protocols/20261210T101500Z-order-status-claude.md` | Working copy, actions taken, commands, expected and actual output, and where to resume |
| A different agent reviews the change independently | `md_reviews/20261210T112000Z-order-status-kimi.md` | What the reviewer checked, which revision, how to reproduce findings, and what remains open |

Here `order-status` identifies the same task across all three directories. The timestamp in the log filename gives the start of the session in UTC. For example, `20261210T101500Z` means December 10, 2026 at 10:15:00 UTC. Reviewers use the time of their review. If two sessions using the same client start together, give them distinct labels such as `codex-cli` and `codex-form` so each writes to its own file.

Link to the specification from each log and review using a relative path. When a finding is fixed, link it to the new revision and the repeat check. Once the feature is accepted, add links from the specification to the implementation and the current guides. For example, the operator’s lookup instructions belong in `docs/order-status.md`. A change to the API response also calls for an update to its Markdown reference. These are the pages people consult to see what they can use today. As the collection grows, a relative-link check in CI can catch a specification pointing to a guide that has moved.

Follow one requirement through all three directories. An independent reviewer can check the code against the specification even if the implementer’s log omits the case.

```{.text .ascii-diagram role="img" aria-label="The specification sets the expected status for A-17 at Passage. The log records the test run. A reviewer checks the same revision against the specification."}
Spec in md_specs/  -->  passage / A-17: Shipped
  |
  v
orders.py  -->  test_orders.py  -->  md_protocols/
  |                                   command and result
  v
Independent check against spec  -->  md_reviews/
on the same revision                  finding and reproduction steps
```

## A master prompt for project orientation {#agent-session-warmup}

When you first open a repository in a coding agent, it helps to give the agent time to get its bearings before you assign any work. You can keep a **master prompt** at the project root for this purpose. It gives each new session a short reading route through the working copy. For example, call the file `S.MD` and start the session with “Open `S.MD` at the project root and follow its reading route.” You can use the same file when you open the project in another client.

Here is what that file might look like for the order service.

```markdown
# Getting to know the order service

Start in the directory containing this file. Read the project rules in AGENTS.md and the overview
in README.md if there is one. The aim is to understand the current working copy. Work on your own.
Read files and inspect Git state. Leave edits, test runs, and service calls for a separate assignment.
Skip md_protocols/ and md_reviews/ during this first visit. The assignment will point you to any records you need.

## Reading route

1. Identify the working copy and record the working directory. In a Git repository,
   check the branch, local changes, and HEAD if there are any commits.
   If a manifest pins a component revision, compare it with the checkout.
2. In orders.py, trace the store and order number from the command line to the operator’s reply.
   Find where a record is selected and where the result becomes a message on screen.
3. Read the cases in test_orders.py if the file is already there.
   Identify which revision has a recorded test run and which behavior is still planned.
   If you find no evidence of a run, leave that question open.
4. Locate the standard test command and any project skills. Note where to find the instructions
   when a later assignment calls for them.

Reply in the chat with a short Markdown summary. Which module owns the lookup? What does it receive and return?
Which files and recorded results support your account? Note any discrepancies you found.
```

`AGENTS.md` gives the standing rules. `S.MD` tells the agent what to read first and when it has seen enough. After the summary, you can separately assign a fix, an investigation, or a review. When resuming interrupted work, include the [log for that particular task](#agent-work-journal) with the assignment.

## Where to look when a check fails {#agent-harness-levels}

Ask four questions to locate a failure. CI (continuous integration) is the system that automatically runs checks when the project changes.

| Layer | Question it answers | Order service example |
| --- | --- | --- |
| Agent client | Which operations are available, and what feedback reaches the agent? | Runs commands in the working directory, reports output, errors, and exit codes, and limits time and permissions. |
| Repository | How can you repeat a check in a fresh session? | Records the Python version, command, and orders from two stores with known statuses. |
| Individual task | How can someone resume an unfinished fix? | The log records the revision, input `passage / A-17`, expected “Shipped,” and last failing check. |
| Independent acceptance and CI | Does the same result hold in a clean copy? | For a lookup change, CI runs the same tests as the developer and records why a check failed. |

## Did changing the instructions or skill help? {#agent-workflow-eval}

Suppose you add the rule “After changing the lookup, query the same number in two stores” to `AGENTS.md`. The agent then fixes the A-17 bug on its first attempt. How can you tell whether the rule helped and whether you should keep it for other tasks?

Pick a few past tasks with known acceptance criteria. In one, the lookup confuses the stores. In another, it misses a number with surrounding spaces. In a third, the service already works and the help text needs an edit. Save the starting revision, data, and assignment for each. Check each outcome independently, including the actual help text in the third task.

Run each task several times with the old and new `AGENTS.md`. Start each attempt in a fresh session with its own copy of the starting revision. Keep the model, permissions, tools, and limits the same. You can compare two versions of a skill this way too. If you change the client and model along with the rule, the result applies to the whole configuration. To isolate the rule, repeat the comparison with the same client and model.

Save the comparison as a Markdown run log, for example `md_protocols/20261210T140000Z-harness-eval-codex.md`. For each task, record how many attempts passed acceptance out of the total, how often you had to intervene, and the cost of all attempts, including failures. If lookup fixes become more reliable but a help edit now triggers unnecessary runs, narrow the wording of the rule. Repeat the comparison on a task you didn’t use to tune it. [Evaluating agent workflows](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

Continue to the [automated lookup check](#agent-script-parity), then [turn the agent’s scripts into reusable checks](#agent-harness-growth). If your agent needs an external service, see [the operator’s permissions](#agent-tool-identity).
