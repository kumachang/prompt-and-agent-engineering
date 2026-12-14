# How to use this book {#-}

**First steps for engineers new to machine learning.** Start with five short examples. You only need to read tables and JSON. All the data are in the book. Predict the result before checking the explanation.

1. [Label four reviews](#task-acceptance). What counts as the author's opinion of the product?
2. [Compare two prompts on 100 cases](#eval-paired-holdout). How many errors did the new version fix and how many did it introduce?
3. [Find the missing passage P2](#rag-evidence). How did an accurate quotation lead to a wrong answer?
4. [Follow one token choice](#greedy-sampling). Can the runner-up win?
5. [Inspect an unfinished JSON object](#11-temperature00-top_k1-grammar). Why can a valid prefix still lead to an incomplete answer?

**Core course** marks the required chapters for a complete first pass. After the five examples, start with [how a model works](#i). When optional chapters come next, follow “Continue core course” to skip to the next required chapter. Save **Further study** for a second pass. Use **Reference** chapters as needed. The progress line shows how many topics you have completed in the whole book and in the core course.

**Planning your time.** Allow about 9–17 hours for the core course with knowledge checks, or 13–24 hours for the whole book including further study and references. Add 4–8 hours to run the examples. These estimates cover one edition and are based on the amount of material. Allow extra time for setup and model downloads.

**If you already have a task in mind**, follow a row in the table.

| What you want to do | A path through the book |
| --- | --- |
| Give a model a task and check its answer | [Define success](#task-acceptance), [check input size](#11-context-window), and [compare two prompts on the same inputs](#eval-paired-holdout). For document-based answers, [verify the citation](#rag-evidence). |
| Control generation | Study [token choice](#greedy-sampling), [temperature](#21-temperature), and [stopping conditions](#6). Use JSON to [test what a grammar guarantees](#11-temperature00-top_k1-grammar). |
| Choose how to phrase a prompt | Decide [whether you need a model](#1-llm), [compare block orders](#2), and try the [template](#11_1) and [checklist](#14-). |
| Set up a project for agentic development | Inspect the [project layout](#agent-project-records). Record [rules in `AGENTS.md`](#agent-repo-instructions) and [a reading guide for a new session](#agent-session-warmup). |
| Build and verify an agent harness | Prepare [data and commands](#agent-harness), [limit permissions](#agent-action-permissions), and [repeat the check in a fresh session](#agent-harness-levels). |
| Grow a harness from an agent’s scripts | [Extract shared operations](#agent-harness-growth), [combine API and UI checks](#agent-harness-interfaces) and [measure token savings](#agent-harness-cost). |
| Ask an agent to fix a bug | [Reproduce the A-17 bug](#agent-first-observation), [record the requirements](#agent-spec-example), and [automate the check](#agent-script-parity). |
| Deliver a feature in small increments | [Choose one scenario](#agent-feature-milestones), [check what the user sees](#agent-order-criteria), and decide [whether to start the next increment](#agent-entropy-routine). |
| Stabilize a change and preserve the architecture | [Look for duplicate rules](#agent-entropy-signals), [check module boundaries](#agent-review-example), and [resolve discrepancies](#agent-entropy-refactor). |
| Check whether tests catch a defect | [Introduce a known defect in a copy](#agent-independent-verification), [add the missing test](#agent-regression-suite), and [verify the independence of expected results](#agent-verifier-audit). |
| Organize an independent review | [Give reviewers the same revision](#agent-review-input), [assign risks to investigate](#agent-review-example), and [recheck fixes before merging](#agent-review-decision). |
| Resume work in another session | [Save a work log](#agent-work-journal), [reproduce the last result](#agent-resume-journal), and [return to the feature plan](#agent-next-milestone). |

If you come across an unfamiliar term, open the [concept map](#vi). It links each term to the section that explains it. To look up a particular generation setting, use the [decoding reference](#appendix-a).

For hands-on coding, start with [order A-17](#agent-development) in an empty folder with Python 3. In the [prompt order experiment](#prompt-order-reproduction), you can prepare the inputs before starting a local model server.

Phrases such as “the model knows” or “the model chooses” describe observable behavior for a particular input. The prompt experiments retain the instructions used in the original comparisons. Translating a prompt changes the experiment. If your working interface is in Russian, for example, repeat the comparison with Russian instructions on the same records.
