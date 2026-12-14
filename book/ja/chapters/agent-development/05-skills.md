# When to turn a check into a skill {#agent-skills}

For a one-time check, a command is enough. When the same procedure recurs across tasks, package it as a **skill**: describe when to use it and what results to provide. We already have [five automated lookup tests](#agent-regression-suite).

## What belongs in SKILL.md {#agent-skill-authoring}

**Before you start.** Run the [five tests](#agent-regression-suite) first with `python3 -m unittest -v test_orders`. You can follow the procedure manually. To check automatic discovery, use a client that supports skills.

Consider a skill called `check-orders`. In the Agent Skills format, it has a directory, a `SKILL.md` file, and a small set of metadata. The `name` value matches the directory name. The agent client uses the `description` to decide which tasks the skill fits. Examples, references, or scripts can sit alongside it. Try the following file with `orders.py` and `test_orders.py` from the main exercise.

```markdown
---
name: check-orders
description: Checks order lookup after changes to store filtering, number comparison, or handling of missing orders.
---

1. In the directory containing orders.py and test_orders.py, run python3 -m unittest -v test_orders.
2. Run these three commands even if all tests passed.
   python3 orders.py --store depot --number A-17
   python3 orders.py --store passage --number A-17
   python3 orders.py --store passage --number B-04
3. Record the test count and result in the Markdown session log in md_protocols/.
   Record each command’s output and exit code. Compare them in order with the expected results
   “Ready for pickup” (0), “Shipped” (0), “Order not found” (1).
   Mark the check as failed if any output or exit code differs.
   If a different test failed, repeat the command using that test’s inputs as well.
```

The rule “check both stores after a change” applies across the project. The `check-orders` skill specifies when to run the commands, in what order and how to verify the result. A tool executes the commands. Local Python is enough here. If you need an external tool, you can connect it to the client via MCP. [How MCP works](#60-mcp) · [Agent Skills specification](https://agentskills.io/specification)

```{.text .ascii-diagram role="img" aria-label="Within the harness, project rules and skill instructions guide the choice of action. A local command and a tool connected via MCP are two ways to act."}
                  Agent harness

   AGENTS.md                       SKILL.md
   project rules                   steps for
   for every task                  checking lookup
         |                              |
         +--------------+---------------+
                        v
                  Choose a tool
                 /             \
  Local command                 External tool
  python3 -m unittest           via MCP if needed
```

## Using a skill in Claude Code {#agent-skill-discovery}

To try `check-orders` in a local **Claude Code** session, put the file at `.claude/skills/check-orders/SKILL.md` and open the project in the client. After changing the lookup, invoke the skill with `/check-orders`. Its description matters when the agent selects a skill on its own. Suppose you pick up the work tomorrow in a different client and `/check-orders` is missing. For this task, give the agent the path to `SKILL.md` and ask it to follow the steps. If you expect to use it regularly, check where that client discovers project skills. [Skills in Claude Code](https://code.claude.com/docs/en/skills)

With progressive loading, the client initially exposes a catalog of names and short descriptions. When a skill is selected, it provides the main instructions. The agent reads supporting files as needed, so dozens of long procedures do not fill the context window on every task. Execution depends on the available tools, permissions, and installed environment. If test data is unavailable, state which case remains to be verified. [Tests for the exercise](#agent-regression-suite) · [Adding skill support to a client](https://agentskills.io/client-implementation/adding-skills-support)

```text
available skill descriptions → does the task match?
                              ├─ yes → open SKILL.md → read the resource you need → verify the result
                              └─ no  → handle the task normally
```

| Request used to check the skill | Expected behavior |
| --- | --- |
| “After changing the lookup, check the same number in two stores.” | Follow the procedure and report the statuses and the result for a missing order. |
| “I fixed a comma. Show me what changed.” | Show the change. Run the full order checks if requested or required by project rules. |
| “What does ‘Ready for pickup’ mean?” | Explain the status. The request asks for neither a lookup change nor a test. |

## What to check before updating a skill {#agent-skill-provenance}

Suppose the author of `check-orders` moves its commands from `SKILL.md` into `scripts/check_orders.py`. The menu name stays the same. The new code runs only if the client permits and executes the command that invokes the script.

1. Identify the repository the installed copy came from and the revision that was reviewed. Compare the entire skill directory with the proposed revision, including the script and dependencies. Pinning a revision makes the choice reproducible. Compare any hash with a value from a trusted source.
2. Read the changed command. If a simple lookup suddenly needs a networking library, a production credential, or permission to edit orders, determine which agreed task requires that access. Check the origin of a new package and what it installs. A name that matches a model suggestion is insufficient.
3. Try the update on fictional orders in the exercise directory without production credentials. Record the revision and the two stores’ responses in a Markdown log for the skill update in `md_protocols/`. For an MCP server, likewise check the source, version, and actual startup command. [Where permissions are checked](#agent-tool-identity) · [Contents of an Agent Skills directory](https://agentskills.io/specification)

## Codex instruction file reference {#agent-instruction-discovery}

**Notice the S.** Codex looks for `AGENTS.md` by default. To support an existing `AGENT.md` name, configure `project_doc_fallback_filenames = ["AGENT.md"]`. In the same directory, the standard name takes precedence over a fallback. Check discovery rules separately for other clients. [Project instructions in Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

In a Git project, Codex starts with personal instructions from the Codex directory (usually `~/.codex`), then reads files from the project root down to the working directory. Closer files refine the general instructions. It takes at most one file per directory, with `AGENTS.override.md` taking precedence over `AGENTS.md`. In a larger project, import-specific rules might live in `services/import/AGENTS.md`. Starting from the root does not automatically include that nested file in the startup chain. Start a new session in `services/import` and ask it to list the instructions it read and the test commands. [Instruction discovery order](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
