---
id: UC-IMPL-02
title: Accept a batch
status: active
version: 0.1.0
rev: 0
maturity: draft
area: IMPL
persona: [PER-DEV]
serves: [F-IMPL-1]
realizes: [F-IMPL-1.UC-1]
satisfies: [F-IMPL-1.AC3, F-IMPL-1.AC4]
source: [SRC-2#UC-IMPL-02]
actors: [queue-analyst agent, PER-ARC]
screens: [SCR-IMPL-01, DLG-IMPL-01, SCR-IMPL-02]
hash: 55acd3d0b8d1
pins: [definition@0.2.0]
---

G1: Accept the batch of issues the queue-analyst agent filed for a work item, once the agent states that no question is open, so that every issue is planned in the queue.
P1: The queue-analyst agent has run sdd-decompose for a work item; its issues exist at ready and carry spec references and an analysis.
P2: The person acts as Developer and the issues are not yet planned.
T1: The person clicks Accept batch… on a work item that shows a batch band in the queue (SCR-IMPL-01), or opens the matching inbox row (SCR-SHELL-06).
S1: The queue shows the work item with a band 'Batch of 6 issues filed by queue-analyst, not accepted' above its issues in dependency order (SCR-IMPL-01).
S2: The sheet lists each issue with its requirement, priority, dependencies and wave, and quotes the agent's statement of open questions (DLG-IMPL-01).
S3: The person may open an issue from the list to read it (SCR-IMPL-02), or untick an issue to leave it out of this acceptance.
S4: When the statement says no question is open, the person clicks Accept batch (DLG-IMPL-01).
S5: The app plans each ticked issue in dependency order and adds a comment to each naming who accepted and in which role.
S6: The sheet closes; every accepted issue shows a planned entry and Run as its next action (SCR-IMPL-01).
X1: S2 — the statement lists an open question → Accept batch is disabled and its hover text names the question; the person answers it (UC-IMPL-04) or asks the agent to revise the batch.
X2: S5 — an issue is no longer at ready, or already holds an entry → it is skipped and listed with the reason; the others are planned.
X3: S5 — a command fails → a banner names the failed command with Retry and Show log (PAT-5); the entries planned so far stay and are shown.
O1: One planned queue entry per accepted issue and one comment per issue 'Batch accepted by human:<alias> as Developer'. No label changes; the issues stay at ready.
K1: Accepting a batch is the developer's confirmation, not an approval of the issues; no `approved` label is set (F-IMPL-1.N2, UXQ-1).
W1: `sio issues list --label ready`, then `sio issues enqueue --action implement --plan <id>…` in the order `sio plan` gives, and `sio issues comment <id> --actor human:<alias>`; `sio issues queue` shows the result.
