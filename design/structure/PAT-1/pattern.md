---
id: PAT-1
title: Gate decision with evidence
status: active
version: 0.1.0
rev: 0
maturity: draft
serves: [F-SUITE-5]
source: [SRC-2#interaction-patterns, SRC-2#UXD-19]
hash: 2ffce37f1390
pins: [definition@0.2.0]
---

R1: A gate is decided only in the gate sheet (DLG-GATE-01), opened by a person from the inbox, an item's primary action or ⌘↩; never from an agent's terminal.
R2: The sheet shows the evidence the gate needs (the item, its diff or report, the checks that ran) and what deciding it changes (suspects raised, issues pushed, versions bumped).
R3: The primary action is disabled until the evidence exists; its help says what is missing.
R4: Approve, Request changes (with a comment, sets feedback-provided) and Reject (with a reason, closes not_planned) are the outcomes; the acting role and the person's alias are recorded.
R5: The sheet records the content hash it showed; if the item changed before the decision is written, the decision is refused and the sheet shows what changed.
R6: Consecutive gates waiting on the same person may be decided in one sheet as numbered steps (gate chaining); each still writes its own record.
X1: Approving feature F-12: evidence = the drafted feature, the reviewer's findings (none open), no clarification markers left; consequence = applied with `sio change apply`, design issues filed by `sio handoff`.
