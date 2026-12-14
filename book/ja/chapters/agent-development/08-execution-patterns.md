# Picking up the work when your agent becomes unavailable {#agent-execution}

For this handoff, take the project as it stood before acceptance. The directory already contains `orders.py` with the A-17 lookup bug and `test_orders.py` with the [first four tests](#agent-script-parity). You have reproduced the bug. You asked Claude Code to fix the lookup. While you were replying to support, the client reported that you had hit your usage limit. The agent’s last message was “I’ll check the condition in `find_status`.” Did it save a change? Did it run the tests? The conversation leaves both questions open.

## What to save while the agent is available {#agent-handoff}

**Before you start.** Use a separate copy with four tests. Keep the five-test version for the next chapters. The Git variant needs a baseline commit. To simulate two sessions, use two terminals and hand over only the files and the journal entry.

For a small fix, it makes sense to stay in the same session while it is available and already has the evidence it needs. As soon as the agent reproduces the failure, ask it to record the command and actual result in its Markdown session log in `md_protocols/`. Add another entry when a file changes, a check finishes, or the agent reaches a question only you can answer. A few lines at each of these points let you pick up the work after an unexpected interruption.

## One Markdown log per session {#agent-work-journal}

Here is what you find in `md_protocols/20261210T101500Z-order-status-claude.md` after the interruption. Filenames, times, and revisions in these examples are illustrative. Search for `order-status` in the filenames to find all the records for this task. [Directory and naming conventions](#agent-project-records)

```markdown
# Order status in the selected store

Requirements: [lookup specification](../md_specs/order-status.md).
Working copy: branch order-status, starting commit 7a2c19b.
Sample records and lookup command in orders.py, four checks in test_orders.py.

## 10:15 · Claude Code · Failure reproduced
python3 orders.py --store passage --number A-17 → “Ready for pickup,” exit 0.
Passage’s source record says “Shipped.”
python3 orders.py --store depot --number A-17 → “Ready for pickup,” exit 0, as expected.
Next: check whether find_status tests the store when selecting a row.
```

## Resuming work {#agent-resume-journal}

If your allowance renews soon and the fix can wait, you can return to the same session. If the fix is due today, choose an available client approved for the project’s code. During provider maintenance, check which service the alternative uses. A different interface may still rely on the same unavailable service or the same account with an exhausted quota.

Suppose Codex is available to you. If the previous agent still has a command running, let it finish or stop it before handing over write access. Open the same working directory. If the new session runs elsewhere, it also needs the local changes, including new files and the log itself. A branch name alone gives it only what is in the repository it can reach. If the original directory is unavailable, start from the last copy you can access and establish what works there.

If the client is new to the project, start with the [project orientation prompt](#agent-session-warmup). Then give it the assignment for the interrupted task:

> Read `md_protocols/20261210T101500Z-order-status-claude.md`. Inspect `git status --short --branch`, `git rev-parse --short HEAD`, and `git diff HEAD -- orders.py`. Leave the files as they are for now. Run both lookup commands from the log and reply in the chat with a short Markdown list of the actual statuses and anything that still needs fixing.

**If you started in an empty directory without Git**, replace the Git commands with a request to compare `find_status` with the [original listing](#agent-order-example). Check whether it compares both the store and the number. Run the same two lookups. Record the path to the working copy in place of the branch and commit.

Suppose the diff already contains the store comparison and both commands now return the expected statuses. The first agent saved the fix. Ask the new agent to run the tests and record the result in its own Markdown session log at `md_protocols/20261210T110000Z-order-status-codex.md`. If Passage still gets the other store’s status, ask it to continue from the failure it just reproduced. In the first case, the next entry would read:

```markdown
# 11:00 UTC · Codex · Checked the edit from the interrupted session
[Requirements](../md_specs/order-status.md) · [Previous session](20261210T101500Z-order-status-claude.md)
Branch order-status, HEAD 7a2c19b. Local orders.py already contains the store comparison.
Repeated both commands from 10:15. Passage → “Shipped,” Depot → “Ready for pickup,” both exit 0.
python3 -m unittest -v test_orders — four checks passed. The change is ready for review.
```

!!! analogy "Everyday analogy"
    In the morning you found a puddle under the kitchen sink, wrote down “drain trap leaks,” and tightened the joint before you got called away. That evening you dry the trap and run water through it. If no new drops appear, you can leave the joint alone. The note tells you where you started. Running water tells you how far you got. After a session drops, inspecting the current file and looking up A-17 again does the same job.

You can safely repeat an order lookup. If the session dropped after sending a request to **create a ticket**, first find out whether the service accepted it. [Recovering after a lost response](#agent-recovery) · [Delivering a larger change across several sessions](#agent-multi-session)
