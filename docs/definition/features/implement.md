---
title: "Features: Implement and supervise agents"
def_version: 0.2.0
status: draft
updated: 2026-12-19
page_id: FEAT.IMPL
---

# Features: Implement and supervise agents

**App:** BuildItOut. **Stage:** Implement.

### F-IMPL-1 — Queue by work item and one clean session per issue

**Requires:** F-SUITE-1

**Problem.** An implementation project holds many issues at different labels, and a developer has to read the issue list, the queue and the git history to learn what to do next. Agent sessions started by hand are often reused, so one issue's context leaks into the next.

**Change.** The developer sees issues grouped by work item in dependency order with the next action, accepts a batch once, and runs each issue in a session of its own. The app only reports and starts; the labels stay the agents' and the plugins'.

**F-IMPL-1.UC-1 — Accept a batch of implementation issues**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The queue-analyst agent has filed a batch for a work item at ready.

**Goal:** Accept the batch once the agent states no open questions.

**Outcome:** Every issue of the batch is planned in the queue and records who accepted it.

**F-IMPL-1.UC-2 — Run an issue in a clean session**

**Actor:** PER-DEV, acting as Developer

**Precondition:** An issue is at ready, its dependencies are done and it is planned.

**Goal:** Have an agent implement the issue in a session of its own.

**Outcome:** The issue is at in-review, or implemented when the work was already committed, with its queue entry finished.

**F-IMPL-1.UC-3 — See what to do next**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The project has implementation issues.

**Goal:** Know which issue to run, review or triage next, and why.

**Outcome:** The developer has picked the next action without reading the issue list or git history.

### F-IMPL-2 — Supervise agent sessions and answer their questions

**Requires:** F-SUITE-1

**Problem.** Agents stop for a question or fail, and nothing says so until the developer looks in the right terminal. A delegated run waits for input in a folder nobody watches.

**Change.** Every session and delegate of the project is listed with its state, waiting and failed ones are marked and reach the inbox, and a question is answered where it is shown.

**F-IMPL-2.UC-1 — Answer a clarification question**

**Actor:** PER-DEV, acting as Developer

**Precondition:** An agent parked an issue at needs-clarification.

**Goal:** Answer so that the issue resumes.

**Outcome:** The answer is on the issue and the issue is on its way back to ready.

**F-IMPL-2.UC-2 — Supervise running and delegated sessions**

**Actor:** PER-DEV, acting as Developer

**Precondition:** At least one session or delegated run exists.

**Goal:** See every session's state and act on the ones that need the person.

**Outcome:** No waiting or failed session goes unseen.

### F-IMPL-3 — Inspect an issue: trace, evidence and cost

**Requires:** F-SUITE-1

**Problem.** What an agent did on an issue is spread over comments, commits and cost logs, and a developer cannot tell whether the evidence is complete.

**Change.** One view per issue joins the trace, the evidence the agent handed off and the cost, and says what is missing.

**F-IMPL-3.UC-1 — Inspect an issue**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The issue exists.

**Goal:** Read an issue's trace, evidence and cost.

**Outcome:** The developer knows whether the issue is complete and can judge it.

**F-IMPL-3.UC-2 — Implement or edit an issue by hand**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The issue is at ready or in-review.

**Goal:** Change the work by hand and have the agent check it.

**Outcome:** The tests, documents and challenger results describe the changed work.

### F-IMPL-4 — Keep the ledger, upstream changes and forge in step

**Requires:** F-SUITE-1

**Problem.** After the specification moves, nobody knows which requirements the code still implements at the old version, and forge and local issues drift apart.

**Change.** The developer sees pending ledger work, runs reconciliation after a dry run, and settles forge conflicts one by one.

**F-IMPL-4.UC-1 — Find pending ledger work**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The specification has a newer version than some ledger rows.

**Goal:** See what the implementation still owes.

**Outcome:** The developer knows which requirements to rework.

**F-IMPL-4.UC-2 — Reconcile after an upstream change**

**Actor:** PER-DEV, acting as Developer

**Precondition:** An upstream tier moved.

**Goal:** Apply the change to the project's items.

**Outcome:** Hand-offs are applied and suspects are cleared or raised as issues.

**F-IMPL-4.UC-3 — Settle forge sync conflicts**

**Actor:** PER-DEV, acting as Developer

**Precondition:** The forge and the local store disagree on some issues.

**Goal:** Settle each disagreement.

**Outcome:** Forge and store agree.

## Revision history

| Version | Date | Change |
|---|---|---|
| 0.2.0 | 2026-12-19 | Page created |
